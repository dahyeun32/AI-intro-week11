# 인공지능개론 11주차 과제 — 차원축소(PCA) 실습

| 파일 | 내용 |
|---|---|
| `practice1_covariance.py` | 실습 1 (p.12): 평균을 뺀 데이터로 공분산 행렬 계산 (n으로 나눔, `ddof=0`) |
| `practice2_sample_covariance.py` | 실습 2 (p.14): 표본 공분산 행렬 계산 (n-1로 나눔, `ddof=1`) |

## 실행
```bash
pip install numpy
python practice1_covariance.py
python practice2_sample_covariance.py
```

## 실행 결과 요약
- 실습 1: 평균 `[1.4500 0.2200]`, 공분산 행렬 `[[0.0105 0.0040] [0.0040 0.0056]]`, NumPy 결과와 일치: True
- 실습 2: 평균 `[2.7500 7.2500]`, 표본 공분산 행렬 `[[2.9167 7.0833] [7.0833 18.2500]]`, NumPy 결과와 일치: True
