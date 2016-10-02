## MVC흐름으로 로그인과 회원가입 웹프로그램 만들기
---
### 전체적인 MVC 흐름도

######jsp에서 입력받은 data들을 서블릿에 가져와서 java beans인 MemberService를 통해 수행하고 return된 결과를 해당jsp로 forwarding시켜준다.
---
## 프로그램설명
Model패키지 : 외부에 영향을 받지않도록 private으로 설정한 변수(id,password,name,gender,email)들만 있는 Member클래스  
View : jsp를 통해 보여지는 부분  
Controller패키지(Servlet) : DoLogin,DoRegister,Home   
service: MemberService hashmap에 회원정보들을 저장하고 저장된 정보들로 로그인<login()>을 하거나 회원을 추가<addMember()>시키는 부분  
MemberService는 싱글톤패턴이다.
#####>*싱글톤패턴: 객체를 하나만 생성해서 여러개 객체 연결가능  

###1. 회원 가입시

초기화면(index.jsp)에서 registerForm.jsp으로 이동한다.  
registerForm.jsp에서 입력받은 id,password,name,gender,email를 DoRegister.java라는 서블릿에 가져온다.   
서블릿은 MemberService의 주소를 가리켜 MemberService에 있는 addMember(member)를 통해 요청받은 member변수객체를 value값으로 hashmap에 추가시켜준다.( key값은 아이디)  
   여기서 member객체가 null이면 ->error.jsp /아니면->registerSuccess.jsp로 이동해 결과를 보여준다.  


                  
###2. 로그인시

초기화면(index.jsp)에서 loginForm.jsp으로 이동한다.  
loginForm.jsp에서 입력받은 id와 password를 DoLogin.java라는 서블릿에 가져온다.   
MemberService의 주소를 가리켜 MemberService에서  Login(id,password)함수에서 Hashmap에 입력받은 id와 password가 존재하는 지 찾고
존재하면 value값인 member변수를 리턴/존재하지않으면 null을 리턴해준다.  
서블릿에서 리턴값을 이용해 jsp로 결과를 보여준다.  


