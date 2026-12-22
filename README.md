# NASA 터보팬 엔진 잔여 수명(RUL) 예측 프로젝트

## 목표
잡음 낀 엔진 센서 데이터로 보이지 않는 열화 상태를 추정하고 엔진이 고장 나기까지 남은 수명(RUL)을 예측한다.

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
