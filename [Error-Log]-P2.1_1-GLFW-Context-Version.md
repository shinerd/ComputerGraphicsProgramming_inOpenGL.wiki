```cpp
if (glewInit() != GLEW_OK) {exit(EXIT_FAILURE);}
```
이 코드에서 에러가 나길래 브레이크포인트를 찍어봤더니

```cpp
glfwCreateWindow(600, 600, "Chapter2 - program1", nullptr, nullptr);
```
이 부분은 문제가 없는 것으로 확인,

```cpp
glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 4);
glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 1);
```
Mac OS High Sierra가 지원하는 OpenGL 버전은 4.1

***

GLFW_CONTEXT_VERSION_MAJOR, GLFW_CONTEXT_VERSION_MINOR reference:
[glfwWindowHint](https://www.glfw.org/docs/latest/window_guide.html#window_hints)