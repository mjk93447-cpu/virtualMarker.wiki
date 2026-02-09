1. 실행에러 발생

텍스트 파일을 지정후 프로그램 처리 실행시 아래와 같은 에러가 발생한다.

Traceback (most recent call last):
  File "app.py", line 244, in on_run
  File "app.py", line 224, in log
AttributeError: 'PySide6.QtGui.QTextCursor' object has no attribute 'End'

*input txt파일 내용 예시

# x,y
1685,908
1686,908
1687,908
1688,908
1689,908
1690,908
1691,908
1692,908
1693,908
1694,908

인풋파일의 형식에 대해 확인하고 정확히 실행되는 것을 확인하여 다시 깃허브 커밋후 배치파일을 업로드하라.