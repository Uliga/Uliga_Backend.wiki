## Issue 1 : Spring Security + Jwt Token Reissue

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