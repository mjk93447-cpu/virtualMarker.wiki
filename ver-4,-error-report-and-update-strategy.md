ver 4, error report and update strategy

상황1. Mv 특정이 가능한 실제 정상 데이터를 인풋했음에도 아래와 같은 에러가 발생 
먼저 readme의 전략2 해석을 검토하고 다음 문제를 해결해라. Mv는 가상마커로 거북이선 탐색에서 발견되는 x축 직선과 y축 직선을 쭉 길게 연장했을때 만나는 교차점이다.

[1/1] 처리 중: A3FL1SE966IBF205_LEFT_OK_210649-402_edge_coords.txt
  - 파일 읽는 중...
  - 읽은 점 개수: 2820
  - 전략 2 알고리즘 실행 중...
[실패] A3FL1SE966IBF205_LEFT_OK_210649-402_edge_coords.txt
  오류: 거북이 선 경로가 너무 짧습니다.
  상세: Traceback (most recent call last):
  File "app.py", line 251, in on_run
  File "vertualmarker\strategy2.py", line 343, in run_strategy2_on_file
  File "vertualmarker\strategy2.py", line 296, in run_strategy2_on_points
  File "vertualmarker\strategy2.py", line 186, in find_tlsp
vertualmarker.strategy2.Strategy2Error: 거북이 선 경로가 너무 짧습니다.

=== 처리 완료 ===

해결전략1. 거북이선 경로가 너무 짧다는 에러로 보아, 선의 연결중 대각선 부분을 정확히 인식하지 못하는 문제가 있는 것으로 추정됨. 대각선 부분의 연결을 읽을 수 있도록 하고 먼저 거북이 선이 정확히 찾아졌는지 확인을 위해 거북이 선이 찾아지면 거북이선 특정완료 최하단 점좌표 x,y 전체 거북이선 길이 n픽셀과 같이 실제 탐색된 데이터를 로그에 출력하여라. 가장 길게 이어지는 두 선을 정확히 특정하지 못하고 있을 가능성도 있으므로 가장 긴선 2개의 최하단 점좌표 x,y와 길이도 각각 로그에 출력해라.

테스트를 거쳐서 거북이 선이 잘 탐색되는지 확인하고 탐색되지 않는 경우 보완전략을 검토하여 코드수정을 수행하라.

모든 개발과 테스트가 완료되면 깃허브에 커밋푸쉬하고 exe파일을 action에 생성하여라,