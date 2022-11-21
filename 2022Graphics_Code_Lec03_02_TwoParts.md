[수업으로 돌아가기](https://github.com/dknife/2022Graphics/)


``` python
from PyQt6.QtWidgets import QApplication, QMainWindow
from PyQt6.QtWidgets import QVBoxLayout, QHBoxLayout
from PyQt6.QtWidgets import QWidget

from PyQt6.QtWidgets import QGroupBox, QPushButton
from PyQt6.QtCore import *

from PyQt6.QtGui import QPainter, QPen  # 그리기 위짓

import sys

### 기본적인 점을 제공한다.
# 하나의 점은 2차원 좌표로 다루어짐 (x,y) => [x, y] 리스트
POINTS = [ [0,0], [10, 10], [100, 50]]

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

        ### 프로그램 제어 부분
        self.controlGroup = QGroupBox('제어부')
        gui_layout.addWidget(self.controlGroup)

        ### 마우스 입력 및 정점 표시 부분
        self.pointInput = Drawer(parent=self)
        gui_layout.addWidget(self.pointInput)

class Drawer(QWidget):
    def __init__(self, parent = None):
        QWidget.__init__(self, parent)
        self.painter = QPainter()

    def paintEvent(self, event):
        global POINTS

        self.painter.begin(self)
        self.painter.setPen(QPen(Qt.GlobalColor.red, 6)) # 그릴 붓 설정

        nPoints = len(POINTS)
        for i in range(nPoints):
            self.painter.drawPoint(POINTS[i][0], POINTS[i][1] ) 
        self.painter.end()


def main(argv=sys.argv):
    app = QApplication(argv)
    window = MyWindow(title = '정점 데이터 입력')
    window.setFixedSize(800, 400)
    window.show()
    app.exec()

if __name__ == '__main__':
    main(sys.argv)
```