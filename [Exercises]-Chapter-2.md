#### 2.1
* display() 실행 시 마다 초기화 안해주면 화면이 덮어짐
```cpp
glClear(GL_DEPTH_BUFFER_BIT);
glClearColor(0.0, 0.0, 0.0, 1.0);
glClear(GL_COLOR_BUFFER_BIT);
```
* **glGet**
<br>

#### 2.2
* vertex shader 좌표 수정