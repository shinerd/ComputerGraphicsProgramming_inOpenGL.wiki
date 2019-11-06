* glDrawArraysInstanced()는 하나의 C++/OpenGL 호출로 개체를 복사 가능
* instancing을 사용할 때 vertex 쉐이더는 빌트인 변수 gl_InstanceID에 접근 가능, 현재 작동되는 개체의 인스턴스 아이디를 알려줌

<br>

* **GLSL 함수는 invocation 전에 정의 (main 밖에서)**
* 쉐이더에서 v_matrix 계산 (t * r), m_matrix는 보내주지 않음 -> 책이 잘못됨