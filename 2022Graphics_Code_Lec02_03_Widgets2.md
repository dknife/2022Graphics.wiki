[수업으로 돌아가기](https://github.com/dknife/2022Graphics)

``` python
from PyQt6.QtWidgets import QApplication, QMainWindow
from PyQt6.QtWidgets import QLabel, QLineEdit, QVBoxLayout, QWidget

import sys

#### MyWindow 클래스의 시작 ############################
class MyWindow(QMainWindow) : # QMainWindow 상속

    def __init__(self):  
        super().__init__()  # 슈퍼클래스 QMainWindow 생성자 실행

        self.setWindowTitle('나의 첫 윈도우 앱')

        ## 두 개의 핵심 위짓
        self.label = QLabel()
        self.input = QLineEdit()

        ## 두 위짓을 담을 레이아웃
        layout = QVBoxLayout()
        layout.addWidget(self.label)
        layout.addWidget(self.input)

        ## 레이아웃이 담길 위짓 - 이 윈도우의 중심 위짓이 됨
        container = QWidget()
        container.setLayout(layout)

        self.setCentralWidget(container)

        ## 텍스트 입력 위짓과 텍스트 출력 위짓을 연결함
        self.input.textChanged.connect(self.label.setText)

#### MyWindow 클래스의 끝 ############################

def main(argv = sys.argv) :
    ## 윈도우 생성하기
    app = QApplication(argv)
    window = MyWindow()
    window.show()

    app.exec()


if __name__ == '__main__' :
    main(sys.argv)

```