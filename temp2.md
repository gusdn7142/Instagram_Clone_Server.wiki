```bash
📂 src
 └── 📂 main         
      ├── 📂 java          			
      |     └── 📂 com           		
      |          └── 📂 instagram
      |               ├── 📂 domain
      |               |    ├── 📂 post
      |               |    |    ├── 📂 controller 
      |               |    |    |      └── 📄 PostController.java  
      |               |    |    ├── 📂 dao       
      |               |    |    |      ├── 📄 PostDao.interface   
      |               |    |    |      └── 📄 PostImageDao.interface
      |               |    |    ├── 📂 domain   
      |               |    |    |      ├── 📄 post.java   
      |               |    |    |      ├── 📄 PostImage.java   
      |               |    |    |      └── 📄 PostStatus.java   
      |               |    |    ├── 📂 dto      
      |               |    |    |      ├── 📄 GetPostRes.interface
      |               |    |    |      └── 📄 GetPostsRes.interface
      |               |    |    ├── 📂 service   
      |               |    |    |      └── 📄 PostService.java   
      |               |    ├── 📂 user
      |               |    |    ├── 📂 controller 
      |               |    |    |      └── 📄 UserController.java  
      |               |    |    ├── 📂 dao      
      |               |    |    |      └── 📄 UserDao.interface   
      |               |    |    ├── 📂 domain    
      |               |    |    |      ├── 📄 AccountHiddenState.java    
      |               |    |    |      ├── 📄 AccountType.java          
      |               |    |    |      ├── 📄 PrivacyPolicyStatus.java   
      |               |    |    |      └── 📄 User.java   
      |               |    |    ├── 📂 dto     
      |               |    |    |      ├── 📄 GetUserRes.interface
      |               |    |    |      ├── 📄 PatchUserReq.java   
      |               |    |    |      ├── 📄 PostKakaoLoginReq.java 
      |               |    |    |      ├── 📄 PostKakaoUserReq.java 
      |               |    |    |      ├── 📄 PostLoginReq.java 
      |               |    |    |      ├── 📄 PostLoginRes.java 
      |               |    |    |      └── 📄 PostUserReq.interface
      |               |    |    ├── 📂 service   
      |               |    |    |      └── 📄 UserService.java   
      |               ├── 📂 global      
      |               |    ├── 📂 config 
      |               |    |    ├── 📄 interceptorConfig.java  
      |               |    |    ├── 📄 SecurityConfig.java  
      |               |    |    └── 📄 SwaggerConfig.java  
      |               |    ├── 📂 error    
      |               |    |    ├── 📄 BasicException.java  
      |               |    |    ├── 📄 BasicResponse.java  
      |               |    |    ├── 📄 BasicResponseStatus.java  
      |               |    |    └── 📄 InterceptorExceptionHandler.java  
      |               |    ├── 📂 interceptor 
      |               |    |    └── 📄 LoginCheckInterceptor.java  
      |               |    ├── 📂 util   
      |               |    |    ├── 📂 login  
      |               |    |    |    ├── 📄 KakaoService.java  
      |               |    |    |    └── 📄 KakaoUserProfile.java  
      |               |    |    ├── 📂 Regex
      |               |    |    ├── 📂 Scheduler 
      |               |    |    |    └── 📄 Scheduler.java  
      |               |    |    ├── 📂 Security   
      |               |    |    |    ├── 📄 JwtService.java  
      |               |    |    |    └── 📄 Secret.java  
      |               ├── 📂 infra     
      |               |    ├── 📂 aws  
      |               |    |    ├── 📄 AwsS3Config.java  
      |               |    |    └── 📄 AwsS3Service.java  
      |               └── 📄 InstagramApplication.java  
      └── 📂 resources
           └── 📄 applicaiton.yml  
``` 



