# Model, ModelMap
* 둘 다 **addAttribute**를 사용한다.
* 데이터만 저장하고 뷰를 생성하지 않는다.
* return 할 때, 해당 **Mapping으로 return**한다.
* 단, Model은 Interface / ModelMap은 Class 이다.  
--> 즉, **기능은 같다.**

# ModelAndView
* **addObject**를 사용한다.
* setViewName을 통해 View를 저장한다.
* return 할 때, **ModelAndView Type을 반환**한다.
--> 스프링 2.0 버전에서는 ModelAndView 방법 뿐이였다.  

Model 방식도 결국에는 ModelAndView를 통해 ViewResolver로 이동한다.
--> `결국 모두 다 동작은 똑같다.`