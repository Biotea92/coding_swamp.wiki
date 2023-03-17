## Setting
Spring에서는 JWT token을 구현하기 위해서는 라이브러리를 추가해야 했다.  
직접 알고리즘을 구현 할 수 도 있지만 jwt 공식라이브러리를 이용했다.
```gradle
implementation 'io.jsonwebtoken:jjwt-api:0.11.5'
runtimeOnly 'io.jsonwebtoken:jjwt-impl:0.11.5'
runtimeOnly 'io.jsonwebtoken:jjwt-jackson:0.11.5'
```
<br>

## JWT Token Provider
가장 먼저 토큰 생성 / 토큰 검증 / 토큰 가져오기 기능을 가지는 TokenProvider를 만들어주었다.
```java
@Component
public class TokenProvider {

    private static final String TOKEN_TYPE = "Bearer";
    private static final String ACCESS_TOKEN_SUBJECT = "AccessToken";

    private final AuthTokenExtractor authTokenExtractor;
    private final Key secretKey;
    private final long validityInMilliseconds;

    public TokenProvider(AuthTokenExtractor authTokenExtractor,
                         @Value("${jwt.secret}") String secretKey,
                         @Value("${jwt.token-validity-in-milliseconds}") long validityInMilliseconds) {
        this.authTokenExtractor = authTokenExtractor;
        this.secretKey = Keys.hmacShaKeyFor(secretKey.getBytes(StandardCharsets.UTF_8));
        this.validityInMilliseconds = validityInMilliseconds;
    }

    public String createAccessToken(final Long id, final Role role) {
        Date now = new Date();
        Date validity = new Date(now.getTime() + validityInMilliseconds);

        return Jwts.builder()
                .setSubject(ACCESS_TOKEN_SUBJECT)
                .setIssuedAt(now)
                .setExpiration(validity)
                .claim("id", id)
                .claim("role", role)
                .signWith(secretKey, SignatureAlgorithm.HS256)
                .compact();
    }

    public boolean isValidToken(String authorizationHeader) {
        String token = authTokenExtractor.extractToken(authorizationHeader, TOKEN_TYPE);
        try {
            Jws<Claims> claims = getClaims(token);
            return isAccessToken(claims) && isNotExpired(claims);
        } catch (JwtException | IllegalArgumentException e) {
            return false;
        }
    }

    public MemberPayload getPayload(String authorizationHeader) {
        String token = authTokenExtractor.extractToken(authorizationHeader, TOKEN_TYPE);
        Claims body = getClaims(token).getBody();

        try {
            Long id = body.get("id", Long.class);
            Role role = Role.valueOf(body.get("role", String.class));
            return new MemberPayload(id, role);
        } catch (RequiredTypeException | NullPointerException | IllegalArgumentException e) {
            throw new UnauthorizedException("token", "만료된 토큰입니다.");
        }
    }

    public long getValidityInMilliseconds() {
        return validityInMilliseconds;
    }

    private Jws<Claims> getClaims(String token) {
        return Jwts.parserBuilder()
                .setSigningKey(secretKey)
                .build()
                .parseClaimsJws(token);
    }

    private boolean isAccessToken(Jws<Claims> claims) {
        return claims.getBody()
                .getSubject()
                .equals(ACCESS_TOKEN_SUBJECT);
    }

    private boolean isNotExpired(Jws<Claims> claims) {
        return claims.getBody()
                .getExpiration()
                .after(new Date());
    }
}
```
<br>

## JWT Token 발급
토큰은 기본적으로 로그인 시 발급한다. 로그인시 AuthService에서 token을 생성한다. 
```java
String token = tokenProvider.createAccessToken(memberResponse.getMemberId(), memberResponse.getRole());
return new AccessTokenResponse(token, tokenProvider.getValidityInMilliseconds());
```
<br>

## JWT Token 인증 및 인가
여기까지는 문제가 될 코드도 없고 간단하게 토큰을 발급했다.  
많은 Controller에서는 인가가 필요한 상황이면 토큰의 유효성을 검사하고 토큰의 회원정보를 가져와야한다.  
매번 동일한 로직을 작성할 필요가 없기 때문에 Filter 나 Interceptor를 이용해 유효성검사를 진행하고 Resolver를 이용해 회원정보를 가져오기로 했다. 

<br>

먼저 유효성 검증을 위해 Login어노테이션을 활용할 수 있도록 Interceptor를 만들어 주었고
```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Login {

    boolean required() default true;
    boolean admin() default false;
}
```
```java
@Component
@RequiredArgsConstructor
public class AuthenticationInterceptor implements HandlerInterceptor {

    private final TokenProvider tokenProvider;

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        if (!(handler instanceof HandlerMethod) || getLoginAnnotation(handler) == null) {
            return true;
        }

        if (request.getHeader(HttpHeaders.AUTHORIZATION) != null) {
            String authorizationHeader = request.getHeader(HttpHeaders.AUTHORIZATION);
            if (!tokenProvider.isValidToken(authorizationHeader)) {
                throw new UnauthorizedException("token", "만료된 토큰입니다.");
            }

            // 관리자가 필요할 때 auth.admin() == true
            Login auth = getLoginAnnotation(handler);
            if (auth != null && auth.admin() && isNotAdmin(request)) {
                throw new ForbiddenException("role", "관리자가 아닙니다.");
            }
            return true;
        }

        Login auth = getLoginAnnotation(handler);
        if (auth != null && auth.required()) {
            throw new UnauthorizedException("token", "토큰이 존재하지않습니다.");
        }

        return true;
    }

    private boolean isNotAdmin(HttpServletRequest request) {
        MemberPayload payload = tokenProvider.getPayload(request.getHeader(HttpHeaders.AUTHORIZATION));
        return !payload.isAdmin();
    }

    private Login getLoginAnnotation(Object handler) {
        HandlerMethod handlerMethod = (HandlerMethod) handler;
        return handlerMethod.getMethodAnnotation(Login.class);
    }
}
```

<br>

회원 정보를 가져올 수 있도록 AuthenticatedMember어노테이션과 resolver를 만들어주었다.
```java
@Target(ElementType.PARAMETER)
@Retention(RetentionPolicy.RUNTIME)
public @interface AuthenticatedMember {
}

```
```java
@Component
@RequiredArgsConstructor
public class AuthenticatedMemberResolver implements HandlerMethodArgumentResolver {

    private final TokenProvider tokenProvider;

    @Override
    public boolean supportsParameter(MethodParameter parameter) {
        return parameter.hasParameterAnnotation(AuthenticatedMember.class);
    }

    @Override
    public Object resolveArgument(MethodParameter parameter, ModelAndViewContainer mavContainer,
                                  NativeWebRequest webRequest, WebDataBinderFactory binderFactory) {
        String authorizationHeader = webRequest.getHeader(HttpHeaders.AUTHORIZATION);
        if (authorizationHeader == null) {
            throw new UnauthorizedException("token", "토큰을 찾을 수 없습니다.");
        }

        return tokenProvider.getPayload(authorizationHeader);
    }
}
```

<br>

최종적으로 Configuration에 resolver와 interceptor를 등록 해주면 완성된다. 
```java
@Configuration
@RequiredArgsConstructor
public class WebConfig implements WebMvcConfigurer {

    private final AuthenticatedMemberResolver authenticatedMemberResolver;
    private final AuthenticationInterceptor authenticationInterceptor;

    @Override
    public void addArgumentResolvers(List<HandlerMethodArgumentResolver> resolvers) {
        resolvers.add(authenticatedMemberResolver);
    }

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(authenticationInterceptor)
                .addPathPatterns("/**");
    }
}
```

<br>
이렇게 공통적으로 설정해주면 아래와 같이 Controller에서 ** Login **와 ** AuthenticatedMember ** 어노테이션만 달아줘도 손쉽게 인증 및 인가를 진행할 수 있다.

```java
@Login
@PostMapping("/refresh")
public AccessTokenResponse refresh(@AuthenticatedMember MemberPayload memberPayload) {
    return authService.refreshToken(memberPayload);
}
```
