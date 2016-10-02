Welcome to the helloMVC_2 wiki!


src

controller DoLogin.java, Home.java

model Customer.java

service CustomerService.java

view

error.jsp, help.jsp, loginform.js, success.jsp

index.jsp


<프로그램 동작 원리>
1. index.jsp에서 go to login page 클릭. Home.java로 이동. action값=login.
2. Home.java에서 action값=login으로 저장되고, action값이 login이면 loginform.jsp로 이동.
3. loginform.jsp에서 아이디를 입력함. press를 누르면 DoLogin.java로 이동.

4.DoLogin.java에서 customerId값(아이디)를 저장하고,

고객의 정보를 가지고 있으며(Hash Map) 추가고 찾을 수도 있는 CustomerService 객체 생성.

customerId값을 이용하여 고객을 찾아서 고객 객체를 customer에 저장.

bin에 customer를 "customer"로 저장. ->나중에 success.jsp에서 사용할 수 있음.

ArrayList에 3명의 고객을 정보를 저장. bin에 리스트를 "customerList"로 저장.

success.jsp로 이동.


5.success.jsp에서 bin에 저장된 customer를 이용하여 고객의 id, name, email 출력.

bin에 저장된 customerList를 이용하여 리스트에 저장된 세명의 고객의 id, name, email를 출력.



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
