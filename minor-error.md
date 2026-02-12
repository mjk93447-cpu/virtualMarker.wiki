받아온 점 좌표중에 가장 길게 이어진 선들을 구분하고 가장 길게 이어진 두 선을 선택하고 이 둘을 비교해서 최하단 점의 y좌표값이 더 밑에 쪽인 것을 거북이 선으로 선택해라.
현재 알고리즘은 세번째 길게 이어진 선이 사실 매우 짧은 선인데 이것이 아래에 있을 경우 그것을 선택하여 에러를 만드는 경우가 있다.

[FAILED] Recording 2026-02-12 085434_000100_edge_coords.txt
Immediate action required: Unable to find a vertical segment satisfying FH=15.0.
Details: Traceback (most recent call last): File "app.py", line 512, in on_run File "vertualmarker\strategy2.py", line 515, in run_strategy2_on_file File "vertualmarker\strategy2.py", line 396, in run_strategy2_on_points File "vertualmarker\strategy2.py", line 342, in find_front_head_and_upper_head vertualmarker.strategy2.Strategy2Error: Unable to find a vertical segment satisfying FH=15.0. 