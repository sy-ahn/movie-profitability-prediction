# 🎬 Strategic Profitability Classification for Cinema
영화 수익성 예측 및 흥행 등급 분류

데이터사이언스 수업 팀 프로젝트

## 1. Project Overview

영화 개봉 전 확보할 수 있는 정보를 중심으로 영화의 수익성을 예측하고, 투자 의사결정에 활용할 수 있는 머신러닝 분류 모델을 구축하는 프로젝트입니다.

수익 분포의 편향과 실제 영화 투자 상황을 고려하여 연속적인 수익 금액을 예측하는 대신 적자(Deficit), 일반 흥행(Normal Hit), 대흥행(Mega Hit)의 세 클래스로 분류했습니다.

## 2. Tech Stack

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Requests, TMDB API
- Scikit-learn, XGBoost

## 3. Dataset

- **Data Source**
  - [The Ultimate Film Statistics Dataset for ML (Kaggle)](https://www.kaggle.com/datasets/alessandrolobello/the-ultimate-film-statistics-dataset-for-ml)
  - [TMDB API](https://developer.themoviedb.org/)
- **Data Scope:** 2010년 이후 개봉한 영어 영화
- **Dataset Size:** 1,486개 영화, 17개 컬럼

Kaggle 데이터셋의 영화 목록을 기반으로 TMDB API를 활용하여 추가 데이터를 수집했습니다. 개봉 전 수익성 예측이라는 프로젝트 목적에 맞춰 개봉 이후의 평점과 투표 수 등은 입력 피처에서 제외하고, 감독 및 배우의 과거 작품 정보, 제작사 규모, 시장 경쟁도 등의 신규 피처를 설계했습니다.

본 저장소에는 데이터 수집 및 분석 코드를 제공하며, 원본 및 생성된 CSV 데이터셋은 포함하지 않습니다.

## 4. Feature Engineering

| 구분 | 주요 피처 |
| --- | --- |
| 영화 기본 정보 | 제작비, 상영 시간, 장르, 개봉일, 시리즈 여부 |
| 감독 및 배우 | 개봉일 기준 이전 5년간 작품의 평균 투표 수 |
| 제작사 | 참여 제작사 수, 메이저 제작사 참여 여부, 제작사 작품 수 |
| 시장 경쟁도 | 수집 데이터셋 내 동일 개봉 월의 영화 수 및 제작비 합계 |

## 5. Exploratory Data Analysis

- 데이터 기초 통계 및 결측치 확인
- 제작비와 수익의 분포 분석
- 메이저 제작사 참여 여부에 따른 수익 비교
- 주요 피처 간 상관관계 분석

수익과 제작비에서 우편향 분포가 나타났으며, 수익과 제작비(0.65), 시리즈 여부(0.49) 사이에서 비교적 높은 양의 상관관계를 확인했습니다.

## 6. Target Definition

Profit = Revenue - Budget

| Class | Label | 기준 | 영화 수 |
| --- | --- | --- | ---: |
| 0 | Deficit | 0달러 이하 | 325 |
| 1 | Normal Hit | 0달러 초과 ~ 1억 3천만 달러 이하 | 793 |
| 2 | Mega Hit | 1억 3천만 달러 초과 | 368 |

수익 0달러와 제3사분위수(Q3)를 기준으로 클래스를 정의했습니다.

## 7. Modeling & Results

팀 전체 모델링 과정에서는 Random Forest, XGBoost, AdaBoost를 비교하고, 하이퍼파라미터 튜닝 및 클래스 불균형을 고려한 가중치 적용 실험을 진행했습니다.

최종 모델로는 Sample Weight를 적용한 XGBoost를 선정했습니다.

| Metric | Score |
| --- | ---: |
| Accuracy | 0.6409 |
| Macro F1-score | 0.6081 |
| ROC-AUC | 0.7991 |

투자 위험 관리라는 프로젝트 목적에 따라 전체 정확도뿐만 아니라 적자 영화의 탐지 성능을 중요하게 고려했습니다.

가중치 적용 후 적자 영화의 오분류율이 약 74%에서 60%로 감소했습니다. 다만 일반 흥행 영화의 오분류율은 증가하는 trade-off가 나타났습니다.

## 8. My Contributions

**안서영**

- TMDB API를 활용한 영화 데이터 수집
- 신규 피처 설계 및 데이터셋 구축
- 탐색적 데이터 분석 및 시각화
- 수익 분포 분석 및 분류 타깃 정의

본 레포지터리에는 개인 담당 부분의 구현 코드와 팀 프로젝트 발표 자료를 포함합니다.

## 9. Limitations & Future Work

- 문화적 트렌드, 관객 반응 등 정량화하기 어려운 요인 반영의 한계
- 클래스 불균형 및 적자 영화 탐지 성능 개선 필요
- SNS 등 외부 데이터를 활용한 추가 피처 탐색
- 과거 시점에서 실제 확보 가능했던 정보를 기준으로 피처의 시간적 데이터 누수 여부 검증
- 매출액에서 제작비를 차감한 수익 지표와 실제 영화 순이익 간의 차이

## 10. Project Files

- [Data Collection & Analysis Notebook](./movie_data_analysis.ipynb)
- [Final Presentation](./movie-profitability-prediction-presentation.pdf)
