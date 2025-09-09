# Google OAuth2 & OpenID Connect Integration (Spring Boot)

이 프로젝트는 **Google OAuth2 / OpenID Connect(OIDC)** 인증을 Spring Boot 애플리케이션에 연동하는 방법을 예시로 제공합니다.  
구글 로그인 → 토큰 발급 → 사용자 매핑 → JWT 기반 인증 → Redis 세션 관리 → Spring Security 적용까지의 전체 플로우를 다룹니다.  

---

## 📌 개요
- **인증(Authentication)**: 사용자가 누구인지 확인 (OIDC)  
- **인가(Authorization)**: 사용자에게 어떤 권한이 있는지 확인 (OAuth2)  
- 본 프로젝트는 Google OAuth2와 OIDC를 활용하여 사용자의 이메일을 기반으로 내부 DB 사용자와 매핑 후, JWT 기반 인증을 제공합니다.  

---

## 🔑 OAuth2 vs OIDC
| 구분 | OAuth2 | OIDC (OpenID Connect) |
|------|--------|------------------------|
| 목적 | 권한 위임(인가) | 사용자 인증 |
| 결과 | Access Token | ID Token (JWT) + Access Token |
| 사용자 정보 | 직접 제공하지 않음 | ID Token 및 UserInfo Endpoint 통해 제공 |
| 활용 사례 | API 호출 권한 위임 | 소셜 로그인, 사용자 프로필 연동 |

---

## 🔄 전체 인증 플로우
1. Google Cloud Console에서 OAuth Client ID 발급 및 Redirect URI 등록  
2. 클라이언트가 Google Authorization Endpoint 호출 → 인증 코드(code) 발급  
3. Authorization Code를 Google Token Endpoint에 전달 → Access Token / Refresh Token 발급  
4. Access Token을 이용해 Google UserInfo API 호출 → 사용자 이메일 획득  
5. 내부 DB에서 해당 이메일과 매핑된 사용자 조회  
6. 사용자 정보를 기반으로 JWT(HS256) 생성  
7. JWT를 클라이언트로 전달 및 Redis에 저장  
8. 클라이언트는 모든 요청에 `X-AUTH-TOKEN` 헤더로 JWT 포함  
9. Spring Security Filter에서 JWT 검증 및 UserDetails 로드  
10. Controller 단에서 `@AuthenticationPrincipal`로 사용자 VO 주입  

---

## ⚙ 구현 단계
### 1. GCP 설정
- Google Cloud Console → **APIs & Services > Credentials**
- OAuth Client ID 생성 (웹 애플리케이션 선택)
- **Authorized redirect URIs** 등록

### 2. Authorization Code 요청
```bash
GET https://accounts.google.com/o/oauth2/v2/auth?
 client_id={CLIENT_ID}
 &redirect_uri={REDIRECT_URI}
 &response_type=code
 &scope=openid email profile {drive}, {mail}, {calendar}
```

### 3. Token 발급
```bash
POST https://oauth2.googleapis.com/token
Content-Type: application/x-www-form-urlencoded

code={AUTH_CODE}
client_id={CLIENT_ID}
client_secret={CLIENT_SECRET}
redirect_uri={REDIRECT_URI}
grant_type=authorization_code
```

### 4. UserInfo API 호출
```bash
GET https://www.googleapis.com/oauth2/v3/userinfo
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer {ACCESS_TOKEN}
```

### 5. JWT 발급
```java
public String createToken(String infoData) {
  Claims claims = Jwts.claims().setSubject(JWT_CLAIM_SUBJECT);

  claims.put(JWT_CLAIM_KEY, infoData);

  return Jwts.builder()
      .setClaims(claims)
      .setIssuedAt(new Date())
      .setExpiration(new Date(System.currentTimeMillis() + 3600000)) // 1시간
      .signWith(SignatureAlgorithm.HS256, secretKey)
      .compact();
}
```

### 6. Spring Security Filter
```java
public class JwtAuthenticationFilter extends GenericFilterBean {

	@Override
	public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) throws IOException, ServletException {
		  String token = request.getHeader("X-AUTH-TOKEN");
    
		  if(StringUtils.hasText(token)) { 
			  Authentication authentication = jwtTokenProvider.getAuthencation(token);
			  SecurityContextHolder.getContext().setAuthentication(authentication); 
		  }
    
		  chain.doFilter(request, response);
	}
}
```

### 7. Controller 사용
```java
@GetMapping("/test")
public Map<String, Object> test(
        Locale locale,
        HttpServletRequest request,
        HttpServletResponse response,
        @AuthenticationPrincipal UserVO userVO,   // ★ 로그인된 사용자 정보를 주입받음
        @RequestParam Map<String, Object> params
) {
    Map<String, Object> result = new HashMap<>();
    result.put("locale", locale.toString());
    result.put("user", userVO);        // @AuthenticationPrincipal 로 받아온 사용자 객체
    result.put("params", params);

    return result;
}
```

---

## 📚 참고 자료
- [Google Identity Platform](https://developers.google.com/identity/protocols/oauth2)  
