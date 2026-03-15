### OpenID spec
[text](file:///Users/kamalrana03/Downloads/identity/wikki/img_7.png)
### Flow
  - When you are authenticated but don't have right authority.  
    ![img.png](wikki/img.png)
  - Redirect back to browser and negotiate to authorzation server and return auth code.  
    ![img_1.png](wikki/img_1.png)  
  - Exchange auth code for access token and refresh token.  
    ![img_2.png](wikki/img_2.png)
  - Access protected resource with access token.  
    ![img_3.png](wikki/img_3.png)

### Architecture
- Spring Security OAuth2 Resource Server
- Spring Security OAuth2 Client
- Spring Security OAuth2 Authorization Server
![img_5.png](wikki/img_5.png)




### Single Tenant vs Multi Tenant
![img_6.png](wikki/img_6.png)


### Code
- Allow multiple issuer in SecurityConfig.java
![img_8.png](wikki/img_8.png)  
![img_9.png](wikki/img_9.png)
  - AuthorizationConfiguration.java
  ![img_10.png](wikki/img_10.png) 