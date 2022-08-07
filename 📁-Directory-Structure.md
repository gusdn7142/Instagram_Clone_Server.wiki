```bash
📂 src
 └── 📂 main         
      ├── 📂 java          			
      |     └── 📂 com           		
      |          └── 📂 instagram
      |               ├── 📂 domain
      |               |    ├── 📂 chat
      |               |    |    ├── 📂 controller #채팅 도메인 컨트롤러 계층
      |               |    |    |      └── 📄 ChatController.java  
      |               |    |    ├── 📂 dao       #채팅 도메인 데이터 관리 계층
      |               |    |    |      └── 📄 ChatDao.interface  
      |               |    |    ├── 📂 domain    #채팅 도메인 
      |               |    |    |      └── 📄 Chat.java   
      |               |    |    ├── 📂 dto       #채팅 도메인 데이터 전송 객체
      |               |    |    |      ├── 📄 GetChatRes.interface  
      |               |    |    |      └── 📄 PostChatRes.java   
      |               |    |    ├── 📂 service   #채팅 도메인 서비스 계층
      |               |    |    |      └── 📄 ChatService.java   
      |               |    ├── 📂 comment
      |               |    |    ├── 📂 controller #댓글 도메인 컨트롤러 계층
      |               |    |    |      └── 📄 CommentController.java  
      |               |    |    ├── 📂 dao       #댓글 도메인 데이터 관리 계층
      |               |    |    |      └── 📄 CommentDao.interface  
      |               |    |    ├── 📂 domain    #댓글 도메인 
      |               |    |    |      └── 📄 Comment.java   
      |               |    |    ├── 📂 dto       #댓글 도메인 데이터 전송 객체
      |               |    |    |      ├── 📄 GetCommentAndPostRes.java   
      |               |    |    |      ├── 📄 GetCommentsRes.interface   
      |               |    |    |      └── 📄 GetPostToCommentRes.interface
      |               |    |    ├── 📂 service   #댓글 도메인 서비스 계층
      |               |    |    |      └── 📄 CommentService.java   
      |               |    ├── 📂 commentLike
      |               |    |    ├── 📂 controller #댓글 좋아요 도메인 컨트롤러 계층
      |               |    |    |      └── 📄 CommentLikeController.java  
      |               |    |    ├── 📂 dao       #댓글 좋아요 도메인 데이터 관리 계층
      |               |    |    |      └── 📄 CommentLikeDao.interface
      |               |    |    ├── 📂 domain    #댓글 좋아요 도메인 
      |               |    |    |      └── 📄 CommentLike.java   
      |               |    |    ├── 📂 dto       #댓글 좋아요 도메인 데이터 전송 객체
      |               |    |    |      └── 📄 PostCommentLikeRes.class
      |               |    |    ├── 📂 service   #댓글 좋아요 도메인 서비스 계층
      |               |    |    |      └── 📄 CommentLikeService.java   
      |               |    ├── 📂 follow
      |               |    |    ├── 📂 controller #팔로우 도메인 컨트롤러 계층
      |               |    |    |      └── 📄 FollowController.java  
      |               |    |    ├── 📂 dao       #팔로우 도메인 데이터 관리 계층
      |               |    |    |      └── 📄 FollowDao.interface
      |               |    |    ├── 📂 domain    #팔로우 도메인 
      |               |    |    |      └── 📄 Follow.java   
      |               |    |    ├── 📂 dto       #팔로우 도메인 데이터 전송 객체
      |               |    |    |      └── 📄 PostFollowRes.java
      |               |    |    ├── 📂 service   #팔로우 도메인 서비스 계층
      |               |    |    |      └── 📄 FollowService.java   
      |               |    ├── 📂 followReq
      |               |    |    ├── 📂 controller #팔로우 요청 도메인 컨트롤러 계층
      |               |    |    |      └── 📄 FollowReqController.java  
      |               |    |    ├── 📂 dao       #팔로우 요청 도메인 데이터 관리 계층
      |               |    |    |      └── 📄 FollowReqDao.interface
      |               |    |    ├── 📂 domain    #팔로우 요청 도메인 
      |               |    |    |      └── 📄 FollowReq.java   
      |               |    |    ├── 📂 dto       #팔로우 요청 도메인 데이터 전송 객체
      |               |    |    |      └── 📄 PostFollowReqRes.java
      |               |    |    ├── 📂 service   #팔로우 요청 도메인 서비스 계층
      |               |    |    |      └── 📄 FollowReqService.java   
      |               |    ├── 📂 post
      |               |    |    ├── 📂 controller #게시글 도메인 컨트롤러 계층
      |               |    |    |      └── 📄 PostController.java  
      |               |    |    ├── 📂 dao       #게시글 도메인 데이터 관리 계층
      |               |    |    |      ├── 📄 PostDao.interface   
      |               |    |    |      └── 📄 PostImageDao.interface
      |               |    |    ├── 📂 domain    #게시글 도메인 
      |               |    |    |      ├── 📄 post.java   
      |               |    |    |      ├── 📄 PostImage.java   
      |               |    |    |      └── 📄 PostStatus.java   
      |               |    |    ├── 📂 dto       #게시글 도메인 데이터 전송 객체
      |               |    |    |      ├── 📄 GetPostRes.interface
      |               |    |    |      └── 📄 GetPostsRes.interface
      |               |    |    ├── 📂 service   #게시글 도메인 서비스 계층
      |               |    |    |      └── 📄 PostService.java   
      |               |    ├── 📂 postLike
      |               |    |    ├── 📂 controller #게시글 좋아요 도메인 컨트롤러 계층
      |               |    |    |      └── 📄 PostLikeController.java  
      |               |    |    ├── 📂 dao       #게시글 좋아요 도메인 데이터 관리 계층
      |               |    |    |      └── 📄 PostLikeDao.interface   
      |               |    |    ├── 📂 domain    #게시글 좋아요 도메인 
      |               |    |    |      └── 📄 PostLike.java   
      |               |    |    ├── 📂 dto       #게시글 좋아요 도메인 데이터 전송 객체
      |               |    |    |      └── 📄 PostPostLikeRes.interface
      |               |    |    ├── 📂 service   #게시글 좋아요 도메인 서비스 계층
      |               |    |    |      └── 📄 PostLikeService.java   
      |               |    ├── 📂 user
      |               |    |    ├── 📂 controller #사용자 도메인 컨트롤러 계층
      |               |    |    |      └── 📄 UserController.java  
      |               |    |    ├── 📂 dao       #사용자 도메인 데이터 관리 계층
      |               |    |    |      └── 📄 UserDao.interface   
      |               |    |    ├── 📂 domain    #사용자 도메인 
      |               |    |    |      ├── 📄 AccountHiddenState.java     #enum 클래스
      |               |    |    |      ├── 📄 AccountType.java            #enum 클래스
      |               |    |    |      ├── 📄 PrivacyPolicyStatus.java    #enum 클래스
      |               |    |    |      └── 📄 User.java   
      |               |    |    ├── 📂 dto       #사용자 도메인 데이터 전송 객체
      |               |    |    |      ├── 📄 GetUserRes.interface
      |               |    |    |      ├── 📄 PatchUserReq.java   
      |               |    |    |      ├── 📄 PostKakaoLoginReq.java 
      |               |    |    |      ├── 📄 PostKakaoUserReq.java 
      |               |    |    |      ├── 📄 PostLoginReq.java 
      |               |    |    |      ├── 📄 PostLoginRes.java 
      |               |    |    |      └── 📄 PostUserReq.interface
      |               |    |    ├── 📂 service   #사용자 도메인 서비스 계층
      |               |    |    |      └── 📄 UserService.java   
      |               |    └── 📂 model  #공통으로 사용되는 enum 클래스 정의
      |               |         └── 📄 DataStatus.java 
      |               ├── 📂 global      #전체적인 설정 관리
      |               |    ├── 📂 config #환경설정 관리
      |               |    |    ├── 📄 interceptorConfig.java  
      |               |    |    ├── 📄 SecurityConfig.java  
      |               |    |    └── 📄 SwaggerConfig.java  
      |               |    ├── 📂 error    #에러 클래스 관리
      |               |    |    ├── 📄 BasicException.java  
      |               |    |    ├── 📄 BasicResponse.java  
      |               |    |    ├── 📄 BasicResponseStatus.java  
      |               |    |    └── 📄 InterceptorExceptionHandler.java  
      |               |    ├── 📂 interceptor  #인터셉터 관리
      |               |    |    └── 📄 LoginCheckInterceptor.java  
      |               |    ├── 📂 util   #유틸 클래스 관리
      |               |    |    ├── 📂 login   #카카오 로그인 관련
      |               |    |    |    ├── 📄 KakaoService.java  
      |               |    |    |    └── 📄 KakaoUserProfile.java  
      |               |    |    ├── 📂 Regex
      |               |    |    ├── 📂 Scheduler   #스케줄러 관련
      |               |    |    |    └── 📄 Scheduler.java  
      |               |    |    ├── 📂 Security    #보안 관련
      |               |    |    |    ├── 📄 JwtService.java  
      |               |    |    |    └── 📄 Secret.java  
      |               ├── 📂 infra      #외부 인프라스트럭처 관리
      |               |    ├── 📂 aws   #AWS 서비스
      |               |    |    ├── 📄 AwsS3Config.java  
      |               |    |    └── 📄 AwsS3Service.java  
      |               ├── 📂 test       #테스트 API 관리 
      |               |    ├── 📄 GetTestReq.java  
      |               |    ├── 📄 TestController.java  
      |               └── 📄 InstagramApplication.java  #애플리케이션 실행 클래스
      └── 📂 resources
           ├── 📄 applicaiton.yml   #DB, 외부서비스, 로그 등의 연결 설정
📄 .gitignore  #깃허브 업로드시 제외 파일 관리  
📄 build.gradle                                                                   
📄 README.md
``` 



