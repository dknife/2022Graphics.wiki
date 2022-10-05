[수업으로 돌아가기](https://github.com/dknife/2022Graphics/)

```
## OpenGL import 
from OpenGL.GL import *
from OpenGL.GLU import *
## 추가로 필요한 패키지
from PyQt5.QtWidgets import QOpenGLWidget, QComboBox

#### 프리미티브 선택을 위한 데이터

## 콤보 박스에 사용될 문자열
PRIMITIVES = ['points', 'lines', 'line strip', 'line loop',
                'triangles', 'triangle strip', 'triangle fan',
                'quads', 'quad strip', 'polygon']

PRIMITIVE_VALUES = [GL_POINTS, GL_LINES, GL_LINE_STRIP, 
                    GL_LINE_LOOP, GL_TRIANGLES, GL_TRIANGLE_STRIP,
                    GL_TRIANGLE_FAN, GL_QUADS, GL_QUAD_STRIP,
                    GL_POLYGON]

selected = 0
            

from PyQt5.QtWidgets import QApplication, QMainWindow
from PyQt5.QtWidgets import QVBoxLayout, QHBoxLayout
from PyQt5.QtWidgets import QWidget

from PyQt5.QtWidgets import QGroupBox, QPushButton
from PyQt5.QtCore import *

from PyQt5.QtGui import QPainter, QPen  # 그리기 위짓

import sys

### 기본적인 점을 제공한다.
# 하나의 점은 2차원 좌표로 다루어짐 (x,y) => [x, y] 리스트
POINTS = [ [0,0], [10, 10], [100, 50] ]

class MyGLWidget(QOpenGLWidget):

    def __init__(self, parent = None):
        super().__init__(parent)
    
    def initializeGL(self):
        glClearColor(0, 0, 1, 1)
        glPointSize(4)
        glLineWidth(2)


    def resizeGL(self, width, height):
        ## 투영 설정 (사용하는 카메라 렌즈 설정)
        glMatrixMode(GL_PROJECTION)
        glLoadIdentity()
        glOrtho(0, 240, 380, 0, -1, 1)

    def paintGL(self):
        glClear(GL_COLOR_BUFFER_BIT)
        ## 모델링 설정 (객체의 좌표들을 설정)
        glMatrixMode(GL_MODELVIEW)
        glLoadIdentity()

        glBegin(PRIMITIVE_VALUES[selected])
        for i in range (len(POINTS)) :
            glVertex2fv(POINTS[i])
        glEnd()



class MyWindow(QMainWindow) :

    def __init__(self, title=''):
        QMainWindow.__init__(self)
        self.setWindowTitle(title)

        ### 인터페이스 설정
        central_widget = QWidget()
        self.setCentralWidget(central_widget)

        ### 중심 위짓(central_widget)에 레이아웃 설정
        gui_layout = QHBoxLayout() # 수평 레이아웃
        central_widget.setLayout(gui_layout)

        self.glWidget = MyGLWidget()
        gui_layout.addWidget(self.glWidget)

        ### 프로그램 제어 부분
        self.controlGroup = QGroupBox('제어부')
        gui_layout.addWidget(self.controlGroup)

        control_layout = QVBoxLayout()
        self.controlGroup.setLayout(control_layout)

        ### 프리미티브 선택을 위한 콤보 박스
        primitive_selection = QComboBox()
        for i in range( len(PRIMITIVES)):
            primitive_selection.addItem(PRIMITIVES[i])

        primitive_selection.currentIndexChanged.connect(
            self.selectPrimitive)

        control_layout.addWidget(primitive_selection)

        ### 리셋 버튼 추가
        reset_button = QPushButton('정점 다 지우기', self)
        reset_button.clicked.connect(self.resetPoints)
        control_layout.addWidget(reset_button)
        
        ### 마우스 입력 및 정점 표시 부분
        self.pointInput = Drawer(parent=self)  
        gui_layout.addWidget(self.pointInput)

    def selectPrimitive(self, text):
        global selected
        selected = int(text)
        self.glWidget.update()

    def resetPoints(self, btn):
        global POINTS
        POINTS = []
        self.pointInput.update()


class Drawer(QWidget):
    def __init__(self, parent = None):
        QWidget.__init__(self, parent)
        self.parent = parent
        self.painter = QPainter()

    def paintEvent(self, event):
        global POINTS

        self.painter.begin(self)

        nPoints = len(POINTS)

        for i in range(nPoints):
            self.painter.setPen(QPen(Qt.red, 6)) # 그릴 붓 설정
            self.painter.drawPoint(POINTS[i][0], POINTS[i][1] ) 
            self.painter.setPen(QPen(Qt.blue, 1))# 그릴 붓 변경
            if i>0:
                self.painter.drawLine(
                    POINTS[i-1][0], POINTS[i-1][1],
                    POINTS[i][0], POINTS[i][1] )           
        self.painter.end()

    def mousePressEvent(self, event): # 마우스 클릭 처리 오버라이딩
        x, y = event.x(), event.y()
        print(x, y)
        POINTS.append([x, y])
        self.update()
        self.parent.glWidget.update()



def main(argv=sys.argv):
    app = QApplication(argv)
    window = MyWindow(title = '정점 데이터 입력')
    window.setFixedSize(800, 400)
    window.show()
    app.exec()

if __name__ == '__main__':
    main(sys.argv)

```