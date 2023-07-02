## ⚠️ Issue 1 : Spring Security + Jwt Token Reissue

Spring Security와 Jwt token을 멤버 인증 기능을 구현하던 중, 예외 처리 이슈에 봉착하였습니다.

엑세스 토큰이 만료되면, 백엔드 서버에는 프론트엔드에게 엑세스 토큰이 만료되었다는 에러 코드를 전송해줍니다. 그러면 프론트엔드는 해당 에러 코드를 보고 토큰 재발급 요청을 백엔드 서버에게 보내게 됩니다.

스프링 시큐리티 예외처리에 대한 이해가 부족하여서 이슈가 발생하였습니다. 

```java
@Slf4j
@Component
@RequiredArgsConstructor
public class JwtAuthenticationEntryPoint implements AuthenticationEntryPoint {

    private final ObjectMapper objectMapper;

    @Override
    public void commence(HttpServletRequest request, HttpServletResponse response, AuthenticationException authException) throws IOException {
        log.info(String.valueOf(authException.getClass()));
        log.info(authException.getMessage());
        sendResponse(response, authException);
    }

    private void sendResponse(HttpServletResponse response, AuthenticationException authException) throws IOException {
        String result = "서버 에러가 발생했습니다";
        if (authException instanceof BadCredentialsException) {
            result = objectMapper.writeValueAsString(new ErrorResponse(409L, "잘못된 이메일, 비밀번호 입니다."));
            response.setStatus(response.SC_CONFLICT);
        } else if (authException instanceof InternalAuthenticationServiceException) {
            result = objectMapper.writeValueAsString(new ErrorResponse(404L,
                    "존재하지 않는 멤버입니다."));
            response.setStatus(response.SC_NOT_FOUND);
        } else if (authException instanceof InsufficientAuthenticationException){
            result = objectMapper.writeValueAsString(new ErrorResponse(503L, "서버 내부 오류가 발생하였습니다"));
            response.setStatus(response.SC_SERVICE_UNAVAILABLE);
        }




        response.setContentType("application/json");
        response.setCharacterEncoding("utf-8");
        response.setHeader("Access-Control-Allow-Origin","http://localhost:3000");
        response.getWriter().write(result);

    }
}
```

Spring Security는 인증 과정에서 예외가 발생하면 AuthenticationEntryPoint에서 AuthenticationException으로 전달받아 처리합니다. 초기에 토큰이 만료되었을때의 예외처리를 AuthenticationEntryPoint 단에서 처리해주었습니다. 그러던 중 서버 내부에서 예기치 못한 예외가 발생하였을때도, AuthenticationEntryPoint에서 해당 예외를 받아서 처리하여서 서버에게 요청이 무수히 많이 발생하는 이슈가 있었습니다.

예를 들어 프론트엔드가 /member API로 요청을 보냈을때, 서버 내부에서 예기치 못한 오류가 발생한 경우를 들어보겠습니다. 예외처리를 해둔 예외라면 토큰 리이슈와 연결된 응답 코드가 나가지 않을 것이지만, 예외 처리를 해두지 않은 예외가 발생하면, 토큰 리이슈 상황과 동일한 응답 코드가 리턴되게 됩니다. 그렇다면 프론트엔드는 토큰 리이슈 API로 요청을 보낸 다음, 새로운 토큰을 전달 받아 원래 요청을 보낸 API로 다시금 요청을 보내게 되는데, 해당 API에서는 앞선 상황과 같은 오류가 발생하기 때문에 서버로 끊임없이 요청을 보내는 상황이 벌어지게 됩니다.

해당 이슈는 토큰 만료에 대한 예외 처리를 JwtFiler 단에서 처리하면서 해결할 수 있었습니다. JwtFilter 단에서 토큰 만료 상황에 대한 응답을 정의하니, 서버 내부에서 예기치못한 오류가 발생하여도 서버로 끊임없이 요청을 보내게되는 상황을 해결할 수 있었습니다.

## ⚠️ Issue 2: 무중단 배포

끊김없는 서비스를 위해 무중단 배포를 구현해보던 중 이슈가 발생하였습니다. 일반적인 nginx를 이용한 무중단 배포 플로우는 다음과 같습니다.

1. 현재 실행중인 서버의 포트 확인 ex)8080
2. 실행중이지 않은 다른 포트로 서버 실행 ex)8081
3. 8081 포트에 서버가 올라온것이 확인되면 nginx가 바라보는 포트 8081 포트로 변경
4. 8080 포트에 실행중인 서버 kill

위 플로우를 토대로 무중단 배포를 구현하던 중 현재 돌아가는 서버의 포트를 확인하는 단계에서 문제가 있었습니다. 사용한 CI/CD 툴인 깃허브액션에서는 application.yml을 주입하는 단계에서 사용중인 서버의 포트를 확인할 수 없는 문제를 경험하였습니다. 참고한 여러 블로그에서는 Jenkins를 사용하여서 구현하였기에 다른 방법을 찾아야했습니다.

수정한 무중단 배포 플로우는 다음과 같습니다.

1. 8081 포트로 서버 실행
2. 8081 포트에 서버 실행중인것이 확인되면, nginx가 바라보는 포트 8081로 변경
3. 8080 포트 서버 재 실행
4. 8080 포트에 서버 재 실행되면, nginx가 바라보는 포트 8080으로 변경
5. 8081 포트에 실행중인 서버 kill

배포 스크립트는 다음과 같습니다.

```
echo "> run server on 8081"
docker run -d -p 8081:8080 --name spring_server_temp {{도커 repo}}/uliga_backend
echo "> curl -s http://{{서버주소}}:8081/env_profile"
sleep 20

for retry_count in {1..10}
do
  response=$(curl -s http://{{서버주소}}:8081/env_profile)
  up_count=$(echo $response | grep 'server' | wc -l)

  if [ $up_count -ge 1 ]
  then # $up_count >= 1, returns server string
      echo "> Health check success"
      break
  else
      echo "> Health check failed"
      echo "> Health check: ${response}"
  fi

  if [ $retry_count -eq 10 ]
  then
    echo "> Health check retry count exceeded. "
    echo "> Nginx connection fail, exit deploy"
    exit 1
  fi

  echo "> Health check retry..."
  sleep 10
done

echo "> port to change : 8081"
echo "> change port"
docker kill spring_server
docker container prune -f

echo "> run server on 8080"
docker run -d -p 8080:8080 --name spring_server {{도커 repo}}/uliga_backend
echo "> curl -s http://{{서버주소}}:8080/env_profile"

sleep 20

for retry_count in {1..10}
do
  response=$(curl -s http://{{서버주소}}:8080/env_profile)
  up_count=$(echo $response | grep 'server' | wc -l)

  if [ $up_count -ge 1 ]
  then # $up_count >= 1 retry count
      echo "> Health check success"
      break
  else
      echo "> Health check failed."
      echo "> Health check: ${response}"
  fi

  if [ $retry_count -eq 10 ]
  then
    echo "> Health check retry count exceeded. "
    echo "> Nginx connection fail, exit deploy"
    exit 1
  fi

  echo "> Health check retry..."
  sleep 10
done

echo "> port to change : 8080"
echo "> change port"
docker kill spring_server_temp
docker container prune -f
```


위와 같은 플로우로 진행할 것을 결정하고 구현을 해본 결과 동시에 서버 컨테이너 2개를 실행하자 메모리 부족으로 ec2가 다운되는 경험을 하였습니다. swapfile 작성을 통한 추가적인 메모리 확보로 해당 이슈를 해결할 수 있었습니다.

## ⚠️ Issue 3: Nginx 로드밸런싱 + 무중단 배포

프로젝트가 마무리 될 단계에 서버 부하를 줄이기 위해 nginx용 ec2 1개, spring server를 위한 ec2 1개를 추가해서 nginx 1개에 spring server 2개를 로드밸런싱하던 중 이슈가 발생하였습니다. 

nginx를 이용한 로드밸런싱을 하기 위해서는 upstream 내부에 로드밸런싱할 서버 url를 적어주어야합니다. 이때 무중단 배포를 위해서 upstream 내부에 적힌 server의 포트가 변경되어야하는데, 통상적으로 사용하는 include를 이용해서 동적으로 서버의 포트를 변경하는 방법이 적용되지 않았습니다. 해당 이슈를 찾기 위해서 구글링을 진행해본 결과 envsubst 명령어를 이용하면 환경변수에 지정해놓은 값으로 nginx.conf를 작성할 수 있다는 것을 발견하고, 환경변수를 넣어놓은 템플릿 파일을 만들어놓은 다음, envsubst 명령어로 적용한 nginx.conf 파일을 무중단 배포시 작성하는 방법으로 해당 이슈를 해결할 수 있었습니다.

실행한 배포 스크립트는 다음과 같습니다. 

```
echo "> was1 port will change to 8081"
echo "> curl -s http://{{WAS 서버 주소}}:8081/env_profile"
sleep 10
export DOLLAR='$'
export WAS2='{{WAS2 서버주소}}'
for retry_count in {1..10}
do
  response=$(curl -s http://{{WAS 서버 주소}}:8081/env_profile)
  up_count=$(echo $response | grep 'server' | wc -l)

  if [ $up_count -ge 1 ]
  then # $up_count >= 1, returns server string
      echo "> Health check success"
      break
  else
      echo "> Health check failed"
      echo "> Health check: ${response}"
  fi

  if [ $retry_count -eq 10 ]
  then
    echo "> Health check retry count exceeded. "
    echo "> Nginx connection fail, exit deploy"
    exit 1
  fi

  echo "> Health check retry..."
  sleep 10
done

echo "> change was1 port  : 8081"

export WAS1="{{WAS 서버 주소}}:8081"
envsubst < ./env_nginx.conf.template > ./nginx.conf
echo "> Nginx Reload"
docker kill proxy
docker container prune -f
docker-compose -f docker-compose-nginx.yml up -d

echo "> was1 will change to 8080"
echo "> curl -s {{WAS 서버 주소}}:8080/env_profile"

sleep 10

for retry_count in {1..10}
do
  response=$(curl -s {{WAS 서버 주소}}:8080/env_profile)
  up_count=$(echo $response | grep 'server' | wc -l)

  if [ $up_count -ge 1 ]
  then # $up_count >= 1 retry count
      echo "> Health check success"
      break
  else
      echo "> Health check failed."
      echo "> Health check: ${response}"
  fi

  if [ $retry_count -eq 10 ]
  then
    echo "> Health check retry count exceeded. "
    echo "> Nginx connection fail, exit deploy"
    exit 1
  fi

  echo "> Health check retry..."
  sleep 10
done

echo "> change was1 port : 8080"
export WAS1="{{WAS 서버 주소}}:8080"
envsubst < ./env_nginx.conf.template > ./nginx.conf
echo "> Nginx Reload"
docker kill proxy
docker-compose -f docker-compose-nginx.yml up -d
docker container prune -f
```