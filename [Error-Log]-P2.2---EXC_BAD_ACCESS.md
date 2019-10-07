```cpp
if (glewInit() != GLEW_OK) {exit(EXIT_FAILURE);}
```
이 코드에서 제목과 같은 에러가 나길래 브레이크포인트를 찍어봤더니
window 값이 NULL로 반환되었다.

```cpp
glfwCreateWindow(600, 600, "Chapter2 - program1", nullptr, nullptr);
```
이 부분은 문제가 없는 것으로 확인,

```cpp
glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 2);
glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 0);
```
value 값이 예제에는 4, 3으로 설정되어있었지만 웹 상에 상당수의 코드에서는 2, 0으로 설정되어 있음을 발견하여 바꿨더니 실행됐다.
이유는 나도 모른다.