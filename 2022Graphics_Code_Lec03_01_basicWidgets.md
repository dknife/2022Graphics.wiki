[수업으로 돌아가기](https://github.com/dknife/2022Graphics)

``` python
from PyQt6.QtWidgets import QApplication, QMainWindow
from PyQt6.QtWidgets import QVBoxLayout, QHBoxLayout
from PyQt6.QtWidgets import QWidget

from PyQt6.QtWidgets import QGroupBox, QPushButton
from PyQt6.QtCore import *

from PyQt6.QtGui import QPainter, QPen  # 그리기 위짓

import sys
import numpy as np

### 기본적인 점을 제공한다.
# 하나의 점은 2차원 좌표로 다루어짐 (x,y) => [x, y] 리스트
POINTS = [ [0,0], [10, 10], [100, 50]]

class MyWindow(QMainWindow) :

    def __init__(self, title=''):
        QMainWindow.__init__(self)
        self.setWindowTitle(title)



def main(argv=sys.argv):
    app = QApplication(argv)
    window = MyWindow(title = '정점 데이터 입력')
    window.setFixedSize(800, 400)
    window.show()
    app.exec()

if __name__ == '__main__':
    main(sys.argv)
```