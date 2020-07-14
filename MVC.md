### Model 1
![image](https://user-images.githubusercontent.com/45706618/87394867-53ac2b00-c5eb-11ea-8765-9943649b5230.png)  
* HTTP 요청 처리, 프레젠테이션 영역, 비즈니스 로직이 모두 한 곳에서 처리.
* 초기 개발은 쉬워서 규모가 작고 단순 작업에 흔히 사용.
* 하지만 유지보수에 어려움이 있음.
### Model 2
![image](https://user-images.githubusercontent.com/45706618/87395040-9cfc7a80-c5eb-11ea-80cf-2bee968395dd.png)  
* 컨트롤러와 뷰를 구분함.
* 모델2의 디자인은 MVC의 기반이 됨.
* 설계가 복잡하고 난이도가 높음.
### MVC
![image](https://user-images.githubusercontent.com/45706618/87395425-4ba0bb00-c5ec-11ea-80a8-2cb30fa76e25.png)  
1. 모델  
> * 컨트롤러의 요청에 따라 DB에 접근하여 데이터 조회, 생성, 수정 작업을 한다.
2. 컨트롤러  
> * 사용자의 요청을 받아 비즈니스 로직을 수행한다. 모델에게 적절한 데이터의 조회, 생성, 수정을 요청한다. 뷰에 해당 모델을 전달한다. **모델과 뷰의 중재 역할**
3. 뷰  
> * 모델의 데이터를 참조하여 사용자에게 보여줄 화면을 구성한다.
### Layer
![image](https://user-images.githubusercontent.com/45706618/87396309-9cfd7a00-c5ed-11ea-8e14-e16b0c63cb66.png)  
**Presentation Layer**  
* 사용자와 직접적인 상호작용은 하는 뷰를 담은 Layer  

**Controller**  
* Request, Response를 직접 핸들링하는 역할. 클라이언트의 요청을 받아서 Service Layer에게 적절하게 요청 위임. 결과를 Response에 담아서 반환.  

**Service**  
* 실직적인 비즈니스 로직을 담고 있는 Layer.  

**Repository**  
* DB 커넥션을 수행하고 영속성을 관리하는 Layer.  