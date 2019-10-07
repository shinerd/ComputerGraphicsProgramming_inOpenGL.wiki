* 초기화: GLFW - glfwInit() / GLEW - glewInit()
* glfwCreateWindow() : GLFW 윈도우, 이와 연결된 OpenGL 컨텍스트 생성 (옵션은 window hints로)
* window hint : 컴퓨터가 호환되어야 하는 OpenGL 버전 2.0 ("major"=2. "minor"=0) _책에는 4.3으로 되어 있음_
* ==VSync==(vertical synchronization) : glfwSwapInterval(), glfwSwapBuffers() - GLFW windows are by default double-buffered.
* ==double buffering== : there are two color buffers - one that is displayed, and one that is being rendered to. After an entire frame is rendered, the buffers are swapped. Double buffering is used to reduce undesirable visual artifacts.