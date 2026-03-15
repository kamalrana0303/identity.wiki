### OpenID spec
<img width="854" height="506" alt="image" src="https://github.com/user-attachments/assets/8d97613d-2059-478c-a009-2573f1feed06" />
### Flow
  - When you are authenticated but don't have right authority.  
    <img width="594" height="338" alt="image" src="https://github.com/user-attachments/assets/598ef7cb-78bd-408a-ac92-39f3d8c5bac8" />
  - Redirect back to browser and negotiate to authorzation server and return auth code.  
    <img width="594" height="338" alt="img_1" src="https://github.com/user-attachments/assets/278d9dcb-8663-4031-9f9c-475b08338993" />
  - Exchange auth code for access token and refresh token.  
<img width="594" height="338" alt="img_2" src="https://github.com/user-attachments/assets/e084f44a-4e52-4478-a3d6-47ae920fba7a" />  
- Access protected resource with access token.  
    <img width="594" height="338" alt="img_3" src="https://github.com/user-attachments/assets/2b6c884e-02fc-4006-9b0b-110fc59e58bd" />

### Architecture
- Spring Security OAuth2 Resource Server
- Spring Security OAuth2 Client
- Spring Security OAuth2 Authorization Server
<img width="594" height="338" alt="img_5" src="https://github.com/user-attachments/assets/c393f4dc-2a93-4627-bf82-640a3811ec9f" />



### Single Tenant vs Multi Tenant
<img width="594" height="338" alt="img_6" src="https://github.com/user-attachments/assets/4c4889a0-41d6-4a3b-b41a-6534a9617030" />

### Code
- Allow multiple issuer in SecurityConfig.java
<img width="582" height="329" alt="img_8" src="https://github.com/user-attachments/assets/0e8cb109-f73a-484d-b4e7-9b6db03ec58e" />
<img width="849" height="519" alt="img_9" src="https://github.com/user-attachments/assets/d640670e-28a8-4882-adf8-d737b881fbcf" />  - AuthorizationConfiguration.java
<img width="849" height="519" alt="img_10" src="https://github.com/user-attachments/assets/cda2bbcc-806c-4395-bbc0-667407601147" />
