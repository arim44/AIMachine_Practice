# AIMachine_Practice — 머신러닝 · 딥러닝 실습 (Colab)
### 머신러닝 코랩으로 실습

2026.04.16 ~ 04.22, **Google Colab에서 진행한 머신러닝 실습 노트북 모음**입니다. 라이브러리 기초(numpy, matplotlib) → 분류(kNN) → 회귀 → 신경망 → CNN 순서로, 같은 데이터셋(MNIST·Fashion MNIST)을 신경망과 CNN으로 각각 구현해 비교합니다.

---

## 1. 노트북 목록

| 파일 | 주제 | 핵심 내용 |
|---|---|---|
| `numpy_blank.ipynb` | NumPy 기초 | 다차원 배열·행렬 연산, 브로드캐스팅, `y = wx + b` 개념 |
| `matplotlib_blank.ipynb` | Matplotlib 기초 | line / bar / pie / scatter, subplot, 축·범례·스타일 설정 |
| `1_k-NearestNeighbor.ipynb` | k-NN 분류 | k-최근접이웃 알고리즘, 붓꽃(Iris) 데이터 분류 |
| `2_선형회귀.ipynb` | 선형 회귀 | 회귀 분석 개념, 최소제곱·경사하강 |
| `3_로지스틱_회귀.ipynb` | 로지스틱 회귀 | 시그모이드, 다중 입력(가중치 5개) 분류 |
| `4_신경망_기초.ipynb` | 신경망 기초 | 퍼셉트론, 활성화 함수, 은닉층 |
| `5_wine_nn.ipynb` | TensorFlow 입문 | TensorFlow/Keras로 wine 데이터 분류 |
| `6_mnist_nn.ipynb` | MNIST + 신경망 | 손글씨 데이터 로드·정규화 후 Dense 신경망 학습 |
| `6-1_fashion_mnist_nn.ipynb` | Fashion MNIST + 신경망 | 의류 10종 데이터(28×28, 6만/1만 장) Dense 신경망 |
| `7_mnist_ cnn.ipynb` | MNIST + CNN | 색 채널 추가 reshape·정규화 후 합성곱 신경망 |
| `8_fashion_mnist_ cnn.ipynb` | Fashion MNIST + CNN | Feature Extractor + 분류기 구조의 CNN |
| `Untitled0.ipynb` | 메모 | 이미지 삽입용 빈 노트북 |

> `3_로지스틱_회귀(1).ipynb`, `4_신경망_기초(1).ipynb`, `6_mnist_nn(1).ipynb`, `6-1_fashion_mnist_nn(1).ipynb`는 같은 내용의 복사본입니다.

---

## 2. 사용 라이브러리

| 라이브러리 | 용도 |
|---|---|
| `numpy` | 배열·행렬 연산 |
| `pandas` | 데이터 로드·전처리 |
| `matplotlib` | 데이터·결과 시각화 |
| `scikit-learn` | k-NN 등 기본 모델, 데이터셋 분리 |
| `tensorflow` / Keras | Dense 신경망, CNN 모델 구성·학습 |

---

## 3. 실습 흐름

```
numpy, matplotlib 기초
        ↓
k-NN 분류 (Iris)
        ↓
선형 회귀 → 로지스틱 회귀
        ↓
신경망 기초 (퍼셉트론)
        ↓
TensorFlow/Keras (wine) → MNIST 신경망 → Fashion MNIST 신경망
        ↓
CNN (MNIST) → CNN (Fashion MNIST, Feature Extractor)
```

---

## 4. 실행 방법

- Google Colab에서 파일을 열고 셀을 위에서 아래로 실행합니다.
- 로컬에서 실행할 경우:

```bash
pip install numpy pandas matplotlib scikit-learn tensorflow
jupyter notebook
```

---

## 참고

- 교육 과정 실습 기록이며, 각 노트북에 개념 설명(markdown)과 실행 결과가 함께 저장되어 있습니다.
