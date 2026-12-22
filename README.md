# NASA 터보팬 엔진 잔여 수명(RUL) 예측 프로젝트

## 목표
보이지 않는 열화(손상)가 시간에 따라 진행되면서 온도, 압력 같은 센서 값을 움직이고 우리는 잡음 낀 센서 값들로 그 상태를 거꾸로 추정한 뒤에 
추세를 앞으로 늘려 언제 고장 날지(RUL)를 예측한다. (마치 다변량 통계분석에서 배운 Factor Analysis 원리와 동일)

## 데이터
NASA C-MAPSS FD001: 엔진 100대가 정상 상태에서 고장까지 기록한 센서 21개의 시계열
(해수면 운전 조건 1개, 고장 원인: 고압 압축기(HPC) 열화)

## 진행 상황
  - 탐색적 분석 (`NASA_CMAPSS_FD001_EDA.ipynb`)
  - 엔진 수명은 128~362사이클로 3배 가까이 차이 존재. 평균 수명이 아닌 센서 기반 예측 필요
  - 정보 없는 센서 6개 제거, 15개 사용
  - 고장 시점에 맞춰 정렬하면 약 100사이클 전부터 온도는 상승, 압축기 출구 압력은 감소하는 패턴 확인

## 참고
A. Saxena, K. Goebel, D. Simon, N. Eklund, "Damage Propagation Modeling for
Aircraft Engine Run-to-Failure Simulation," PHM08, 2008.
