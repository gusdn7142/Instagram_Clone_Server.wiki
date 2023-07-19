```bash
📂 src
 └── 📂 main         
      ├── 📂 java          			
      |     └── 📂 com           		
      |          └── 📂 instagram
      |               ├── 📂 domain               #도메인 관리
      |               |    ├── 📂 comment           #댓글 도메인
      |               |    |    ├── 📂 controller     #컨트롤러 계층
      |               |    |    |      └── 📄 CommentController.java  
      |               |    |    ├── 📂 dao            #레포지토리 계층
      |               |    |    |      └── 📄 CommentDao.interface  
      |               |    |    ├── 📂 domain         #엔티티 관리 
      |               |    |    |      └── 📄 Comment.java   
      |               |    |    ├── 📂 dto            #데이터 전송 객체
      |               |    |    |      ├── 📄 GetCommentAndPostRes.java   
      |               |    |    |      ├── 📄 GetCommentsRes.interface   
      |               |    |    |      └── 📄 GetPostToCommentRes.interface
      |               |    |    ├── 📂 service        #서비스 계층
      |               |    |    |      └── 📄 CommentService.java   
      |               |    ├── 📂 commentLike       #댓글 좋아요 도메인
      |               |    |    ├── 📂 controller     #컨트롤러 계층
      |               |    |    |      └── 📄 CommentLikeController.java  
      |               |    |    ├── 📂 dao            #레포지토리 계층
      |               |    |    |      └── 📄 CommentLikeDao.interface
      |               |    |    ├── 📂 domain         #엔티티 관리 
      |               |    |    |      └── 📄 CommentLike.java   
      |               |    |    ├── 📂 dto            #데이터 전송 객체
      |               |    |    |      └── 📄 PostCommentLikeRes.class
      |               |    |    ├── 📂 service        #서비스 계층
      |               |    |    |      └── 📄 CommentLikeService.java   
      |               |    ├── 📂 follow            #팔로우 도메인
      |               |    |    ├── 📂 controller     #컨트롤러 계층
      |               |    |    |      └── 📄 FollowController.java  
      |               |    |    ├── 📂 dao            #레포지토리 계층
      |               |    |    |      └── 📄 FollowDao.interface
      |               |    |    ├── 📂 domain         #엔티티 관리 
      |               |    |    |      └── 📄 Follow.java   
      |               |    |    ├── 📂 dto            #데이터 전송 객체
      |               |    |    |      └── 📄 PostFollowRes.java
      |               |    |    ├── 📂 service        #서비스 계층
      |               |    |    |      └── 📄 FollowService.java   
      |               |    ├── 📂 followReq         #팔로우 요청 도메인
      |               |    |    ├── 📂 controller     #컨트롤러 계층
      |               |    |    |      └── 📄 FollowReqController.java  
      |               |    |    ├── 📂 dao            #레포지토리 계층
      |               |    |    |      └── 📄 FollowReqDao.interface
      |               |    |    ├── 📂 domain         #엔티티 관리 
      |               |    |    |      └── 📄 FollowReq.java   
      |               |    |    ├── 📂 dto            #데이터 전송 객체
      |               |    |    |      └── 📄 PostFollowReqRes.java
      |               |    |    ├── 📂 service        #서비스 계층
      |               |    |    |      └── 📄 FollowReqService.java   
      |               |    ├── 📂 post              #게시글 도메인
      |               |    |    ├── 📂 controller     #컨트롤러 계층
      |               |    |    |      └── 📄 PostController.java  
      |               |    |    ├── 📂 dao            #레포지토리 계층
      |               |    |    |      ├── 📄 PostDao.interface   
      |               |    |    |      └── 📄 PostImageDao.interface
      |               |    |    ├── 📂 domain         #엔티티 관리 
      |               |    |    |      ├── 📄 post.java   
      |               |    |    |      ├── 📄 PostImage.java   
      |               |    |    |      └── 📄 PostStatus.java   
      |               |    |    ├── 📂 dto            #데이터 전송 객체
      |               |    |    |      ├── 📄 GetPostRes.interface
      |               |    |    |      └── 📄 GetPostsRes.interface
      |               |    |    ├── 📂 service        #서비스 계층
      |               |    |    |      └── 📄 PostService.java   
      |               |    ├── 📂 postLike          #게시글 좋아요 도메인
      |               |    |    ├── 📂 controller     #컨트롤러 계층
      |               |    |    |      └── 📄 PostLikeController.java  
      |               |    |    ├── 📂 dao            #레포지토리 계층
      |               |    |    |      └── 📄 PostLikeDao.interface   
      |               |    |    ├── 📂 domain         #엔티티 관리 
      |               |    |    |      └── 📄 PostLike.java   
      |               |    |    ├── 📂 dto            #데이터 전송 객체
      |               |    |    |      └── 📄 PostPostLikeRes.interface
      |               |    |    ├── 📂 service        #서비스 계층
      |               |    |    |      └── 📄 PostLikeService.java   
      |               |    ├── 📂 user              #사용자 도메인
      |               |    |    ├── 📂 controller     #컨트롤러 계층
      |               |    |    |      └── 📄 UserController.java  
      |               |    |    ├── 📂 dao            #레포지토리 계층
      |               |    |    |      └── 📄 UserDao.interface   
      |               |    |    ├── 📂 domain         #엔티티 관리 
      |               |    |    |      ├── 📄 AccountHiddenState.java     #enum 클래스
      |               |    |    |      ├── 📄 AccountType.java            #enum 클래스
      |               |    |    |      ├── 📄 PrivacyPolicyStatus.java    #enum 클래스
      |               |    |    |      └── 📄 User.java   
      |               |    |    ├── 📂 dto            #데이터 전송 객체
      |               |    |    |      ├── 📄 GetUserRes.interface
      |               |    |    |      ├── 📄 PatchUserReq.java   
      |               |    |    |      ├── 📄 PostKakaoLoginReq.java 
      |               |    |    |      ├── 📄 PostKakaoUserReq.java 
      |               |    |    |      ├── 📄 PostLoginReq.java 
      |               |    |    |      ├── 📄 PostLoginRes.java 
      |               |    |    |      └── 📄 PostUserReq.interface
      |               |    |    ├── 📂 service         #서비스 계층
      |               |    |    |      └── 📄 UserService.java   
      |               |    └── 📂 model                #공통으로 사용되는 enum 클래스 정의
      |               |         └── 📄 DataStatus.java 
      |               ├── 📂 global               #전체적인 설정 관리
      |               |    ├── 📂 config            #환경설정 관리
      |               |    |    ├── 📄 interceptorConfig.java  
      |               |    |    ├── 📄 SecurityConfig.java  
      |               |    |    └── 📄 SwaggerConfig.java  
      |               |    ├── 📂 error             #에러 클래스 관리
      |               |    |    ├── 📄 BasicException.java  
      |               |    |    ├── 📄 BasicResponse.java  
      |               |    |    ├── 📄 BasicResponseStatus.java  
      |               |    |    └── 📄 InterceptorExceptionHandler.java  
      |               |    ├── 📂 interceptor       #인터셉터 관리
      |               |    |    └── 📄 LoginCheckInterceptor.java  
      |               |    ├── 📂 util              #유틸 클래스 관리
      |               |    |    ├── 📂 login        #카카오 로그인 관련
      |               |    |    |    ├── 📄 KakaoService.java  
      |               |    |    |    └── 📄 KakaoUserProfile.java  
      |               |    |    ├── 📂 Regex
      |               |    |    ├── 📂 Scheduler    #스케줄러 관련
      |               |    |    |    └── 📄 Scheduler.java  
      |               |    |    ├── 📂 Security     #보안 관련
      |               |    |    |    ├── 📄 JwtService.java  
      |               |    |    |    └── 📄 Secret.java  
      |               ├── 📂 infra                #외부 인프라스트럭처 관리
      |               |    ├── 📂 aws               #AWS 서비스
      |               |    |    ├── 📄 AwsS3Config.java  
      |               |    |    └── 📄 AwsS3Service.java  
      |               ├── 📂 test                 #테스트 API 관리 
      |               |    ├── 📄 GetTestReq.java  
      |               |    ├── 📄 TestController.java  
      |               └── 📄 InstagramApplication.java  #애플리케이션 실행 클래스
      └── 📂 resources
           └── 📄 applicaiton.yml   #DB, 외부서비스, 로그 등의 연결 설정
📄 .gitignore                       #깃허브 업로드시 제외 파일 관리  
📄 build.gradle                                                                   
📄 README.md
``` 



