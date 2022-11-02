[수업으로 돌아가기](https://github.com/dknife/2022Graphics)

``` python
from OpenGL.GL import *
from OpenGL.GLU import *

import sys

from PyQt6.QtWidgets import QApplication, QMainWindow
from PyQt6.QtWidgets import QWidget, QHBoxLayout
from PyQt6.QtOpenGLWidgets import QOpenGLWidget
from PyQt6.QtCore import *

import math
import numpy as np

def drawPlane() :
    n, w = 500, 100 
    # n: 체스판 한면의 정점수, w: 체스판 한면의 길이
    
    d = w / (n-1) # 인접한 두 정점 사이의 간격

    #  체스판 그리기
    glBegin(GL_QUADS)
    for i in range(n):
        for j in range(n):
            if (i+j)%2 == 0:
                startX = -w/2 + i*d
                startZ = -w/2 + j*d
                glVertex3f(startX, 0, startZ)
                glVertex3f(startX, 0, startZ+d)
                glVertex3f(startX+d, 0, startZ+d)
                glVertex3f(startX+d, 0, startZ)
    glEnd()

def drawPlane_vertexBuffer():
    n, w = 500, 100 
    # n: 체스판 한면의 정점수, w: 체스판 한면의 길이
    
    d = w / (n-1) # 인접한 두 정점 사이의 간격

    vertexBuffer = [] # 빈 리스트를 생성

    for i in range(n):
        for j in range(n):
            if (i+j)%2 == 0:
                startX = -w/2 + i*d
                startZ = -w/2 + j*d
                vertexBuffer.append([startX, 0.3, startZ])
                vertexBuffer.append([startX, 0.3, startZ+d])
                vertexBuffer.append([startX+d, 0.3, startZ+d])
                vertexBuffer.append([startX+d, 0.3, startZ])

    return vertexBuffer

class MyGLWidget(QOpenGLWidget):

    def __init__(self, parent = None):
        super().__init__(parent)

        self.p = np.array([0, 0.8, 0], dtype=float)
        self.d = np.array([0, 0, 1], dtype=float)
        self.angle = 0.0

        self.listMode = False


    def initializeGL(self) :
        glClearColor(0.0, 0.0, 0.0, 1.0)
        # 평면 그리기를 위한 디스플레이 리스트 준비
        self.planeList = glGenLists(1)
        glNewList(self.planeList, GL_COMPILE)
        # 그리기 코드
        drawPlane()
        glEndList()

        self.vBuffer = drawPlane_vertexBuffer() # 정점 배열을 생성
        glEnableClientState(GL_VERTEX_ARRAY)    # CPU에게 정점 배열 활성화 요청
        glVertexPointer(3, GL_FLOAT, 0, self.vBuffer) # GPU에게 정점 배열 알려주기

    def resizeGL(self, width, height):
        glMatrixMode(GL_PROJECTION)
        glLoadIdentity()
        gluPerspective(60, width/height, 0.1, 105)

    def paintGL(self):
        glClear(GL_COLOR_BUFFER_BIT)
        glMatrixMode(GL_MODELVIEW)
        glLoadIdentity()

        target = self.p + self.d
        gluLookAt(self.p[0], self.p[1], self.p[2], 
                target[0], 0, target[2],
                0, 1, 0)

        if self.listMode:
            glColor3f(0,1,1)
            glCallList(self.planeList)
        else:
            glColor3f(1,1,0)
            drawPlane()

        glColor3f(0,1,0)
        glDrawArrays(GL_QUADS, 0, len(self.vBuffer))

        glFlush()

class MyWindow(QMainWindow):

    def __init__(self, title=''):
        QMainWindow.__init__(self)
        self.setWindowTitle(title)

        self.glWidget = MyGLWidget() 
        self.setCentralWidget(self.glWidget)

    def keyPressEvent(self, e):
        step = np.array([0.07])
        angle = self.glWidget.angle
        angleStep = 0.05

        if e.key() == Qt.Key.Key_W:
            self.glWidget.p += step*self.glWidget.d
        elif e.key() == Qt.Key.Key_S:
            self.glWidget.p -= step*self.glWidget.d
        elif e.key() == Qt.Key.Key_A:
            angle += angleStep            
        elif e.key() == Qt.Key.Key_D:
            angle -= angleStep
        
        self.glWidget.d = (math.sin(angle), 0, math.cos(angle))
        self.glWidget.angle = angle
        
        if e.key() == Qt.Key.Key_L:
            if self.glWidget.listMode:
                self.glWidget.listMode = False
            else:
                self.glWidget.listMode = True

        
        self.glWidget.update() #  새로 그려라

def main(argv = []):
    app = QApplication(argv)
    window = MyWindow('느린 그리기')
    window.setFixedSize(1200, 600)
    window.show()
    app.exec()

if __name__ == '__main__':
    main(sys.argv)
```