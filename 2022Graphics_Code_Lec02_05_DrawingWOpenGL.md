[수업으로 돌아가기](https://github.com/dknife/2022Graphics)

``` python
from OpenGL.GL import *
from OpenGL.GLU import *

from PyQt6.QtWidgets import QApplication, QMainWindow, QVBoxLayout, QWidget
from PyQt6.QtOpenGLWidgets import QOpenGLWidget

from PyQt6.QtWidgets import QSlider  #############
from PyQt6.QtCore import * #### Qt.orientation.Horizontal

import sys

#### MyWindow 클래스의 시작 ############################
class MyGLWindow(QOpenGLWidget) : # QOpenGLWidget 상속

    def __init__(self):  
        super().__init__()  # 슈퍼클래스 QOpenGLWidget 생성자 실행
        self.r = 1.0
        self.g = 0.0
        self.b = 0.0


        self.setWindowTitle('나의 첫 OpenGL 앱')

    def initializeGL(self) :
        glClearColor(0.1, 0.7, 0.3, 1.0)
    
    def resizeGL(self, w: int, h: int) :
        pass
        
    def paintGL(self):
        glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

        ### ???? 아직은 모르지만 모든 OpenGL 코드가 이렇게 한다
        glMatrixMode(GL_MODELVIEW)
        glLoadIdentity()
                
        glColor3f(self.r, self.g, self.b)
        glBegin(GL_TRIANGLES)        
        glVertex3f(-1, 0, 0)
        glVertex3f( 1, 0, 0)
        glVertex3f( 0, 1, 0)
        glVertex3f(-1, 0.5, 0)
        glVertex3f( 1, 0.5, 0)
        glVertex3f( 0,-0.5, 0)
        glEnd()

    def setR(self, val):
        self.r = val / 99
        self.update()

    def setG(self, val):
        self.g = val / 99
        self.update()

    def setB(self, val):
        self.b = val / 99
        self.update()
#### MyGLWindow 클래스의 끝 ############################

class MyWindow(QMainWindow):

    def __init__(self) :
        super().__init__()
        self.setWindowTitle('슬라이더로 색상 제어')

        ### Graphics User Interface 설정
        centralWidget = QWidget()
        self.setCentralWidget(centralWidget)

        layout = QVBoxLayout()
        centralWidget.setLayout(layout)

        self.glWidget = MyGLWindow()
        layout.addWidget(self.glWidget)

        sliderR = QSlider(Qt.Orientation.Horizontal)
        layout.addWidget(sliderR)
        sliderG = QSlider(Qt.Orientation.Horizontal)
        layout.addWidget(sliderG)
        sliderB = QSlider(Qt.Orientation.Horizontal)
        layout.addWidget(sliderB)

        ### 슬라이더 변경시에 연결된 동작 지정
        sliderR.valueChanged.connect(self.glWidget.setR)
        sliderG.valueChanged.connect(self.glWidget.setG)
        sliderB.valueChanged.connect(self.glWidget.setB)


def main(argv = sys.argv) :
    ## 윈도우 생성하기
    app = QApplication(argv)
    window = MyWindow()
    window.show()

    app.exec()


if __name__ == '__main__' :
    main(sys.argv)

```