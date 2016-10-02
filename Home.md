Welcome to the helloMVC_2 wiki!


src

controller DoLogin.java, DoRegister, Home.java

model Customer.java

service CustomerService.java

view

error.jsp, help.jsp, loginFail.jsp, loginform.jsp, registerForm.jsp, success.jsp

index.jsp


<프로그램 동작 원리>
1. index.jsp에서 go to register page 클릭. Home.java로 이동. action값=register.
2. Home.java에서 action값=register으로 저장되고, registerForm.jsp로 이동.
3. registForm.jsp에서 회원가입 폼 작성. doRegister로 이동.
4. doRegister에서 고객의 정보를 객체에 저장. bin에 customer 객체 저장. 성공하면 registerSuccess로 이동.
5. bin 객체를 이용하여 고객의 정보를 출력. index로 다시 이동.
6. go to login page 클릭.
7. Home.java로 이동 후 loginform.jsp로 이동.
8. 아이디와 패스워드 입력. doLogin으로 이동.
9. id와 password를 이용해서 password가 일치하는지 검사하여 맞다면 success.jsp로 이동.
10. bin 객체를 이용하여 고객의 정보 출력.

<코드 설명>

RequestDispatcher dispatcher = request.getRequestDispatcher(page);

dispatcher.forward(request, response);

해당되는 page로 이동하는 코드.

RequestDispatcher : 다른 서블릿이나 JSP로 작업을 위임할 때 사용하는 객체.

서블릿 클래스에서 포워딩이나 인클루딩 할 때 사용한다.

request.setAttribute("customer", customer);

bin에 customer 객체를 "customer"란 이름으로 저장.

${customer.id} 이런 식으로 다른 파일에서 접근 할 수 있다.

lombok이란? 클래스에서 기본적으로 만들어야되는 setter, getter 등을 자동으로 만들어 주는 틀.

이것을 사용하면 코드가 매우 단순해져서 가독성이 좋아짐.

@Data(@Getter, @Setter) 추가해줌.

JSTL코드란? JSP에서 변수선언, if, for문 등을 사용할 수 있게 하는 라이브러리.

<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%> 추가해줌.

프로젝트를 Maven project로 만들어준 후에 pom.xml에 들어가서 lombok과 jstl을 추가해줌.

(추가가 안 될 경우 Preferences - Maven - Download reposionry index updates on startup 체크해준 후 재부팅)
