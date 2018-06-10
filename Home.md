## 직원 급여관리 프로그램 

>  요구 사항
 * Scanner 클래스를 이용하여 사용자가 프로그램에서 입력한 값을 사용할수 있어야한다. 
 * 정규직원과 임시직원으로 나누어 급여를 계산하고 그 직원의 이름과 정보, 급여를 텍스트 파일로 저장 후, 읽기, 초기화, 이어쓰기 기능 
 * 정규직원과 임시직원의 급여 계산 방식 
  ```
      정규직(Permanent) : 기본급 + 보너스 
      임시직(Temporary) : 근무시간 x 시급 
  ```
>  목표
    
     
        두 클래스의 부모클래스(Employee) 클래스는 추상화 시키고 정규직, 임시직 클래스는 이를 상속받고 Employee 클래스에 getPay()
        메소드를 추상메서드로 이 클래스를 상속 받는 Permanent, Temporary 클래스가 오버라이드 할수 있게 한다. 
     

<iframe width="640" height="360" src="https://youtu.be/v-I43y0HA3c" frameborder="0" gesture="media" allowfullscreen=""></iframe>