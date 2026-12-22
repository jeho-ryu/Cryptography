# CKKS Study Plan

> 격자 기반 암호와 다른 동형암호도 함께 공부하는 경우 [32주 통합 과정](../../CURRICULUM.md)을 따른다. 이 문서는 CKKS에 집중하는 단축 과정이다.

[CKKS](./README.md) · [Mathematics](../../01-Mathematics/) · [Lattice-Based Cryptography](../../05-Lattice-Based-Cryptography/) · [Paper Reviews](../../07-Paper-Reviews/)

**20주 · 주 7시간 · 총 140시간**을 기준으로 한다. 정수론, 선형대수학, 공개키 암호론의 기초를 활용하고 현대대수학은 처음부터 시작한다.

> 평문으로 계산한 값과 암호문으로 계산한 뒤 복호화한 값은 얼마나 다를까? 어느 단계에서 차이가 생기며 어떻게 측정할 수 있을까?

마지막 주에는 이 질문에 손계산, 재현 가능한 실험, 논문 근거를 들어 10분 동안 답한다.

## Weekly Routine

| 시간 | 활동 | 남길 기록 |
| --- | --- | --- |
| 2시간 | 교재와 논문에서 이번 주 질문에 필요한 부분 읽기 | 용어와 기호를 내 말로 설명한 노트 |
| 2시간 | 작은 수로 계산하고 결과를 먼저 예측하기 | 계산 과정과 예상값 |
| 2시간 | 예측을 코드나 다른 풀이로 검산하기 | 예상과 실제 결과가 달랐던 지점 |
| 1시간 | 노트를 덮고 3분간 설명한 뒤 GitHub에 정리하기 | 핵심 결론, 출처, 남은 질문 한 가지 |

주 4시간을 확보할 수 있다면 한 주 분량을 두 번에 나눠 진행한다. 각 단계 마지막의 질문에 답하기 어려우면 해당 예제를 숫자만 바꿔 다시 푼다.

## 01 · Algebra for CKKS

**1–4주** · 목표는 $R_q=(\mathbb Z/q\mathbb Z)[X]/(X^N+1)$의 기호를 읽고 작은 예제를 계산하는 것이다.

| 주차 | 주제 | 과제와 결과물 |
| --- | --- | --- |
| 01 | Binary Operations, Groups and Rings | 정수와 정수 행렬의 덧셈·곱셈을 비교한다. 항등원과 역원이 연산에 따라 어떻게 달라지는지 표로 만든다. CKKS 원 논문의 초록을 읽고 해결하려는 문제를 한 문장으로 적는다. |
| 02 | Modular Arithmetic and Fields | 정수의 합동 관계와 동치류를 복습한다. 법 7과 법 8에서 곱셈 역원이 있는 원소를 구하고 환과 체를 구분한다. |
| 03 | Polynomial Rings and Ideals | 다항식 나눗셈을 복습하고, $X^4+1$의 배수들이 이루는 아이디얼과 나머지의 관계를 예제로 설명한다. |
| 04 | Quotient Rings | $(1+X^3)(2+X^2)$를 $X^4+1$로 줄인 후 계수를 법 7로 정리한다. Python으로 검산하고 $X^4-1$을 쓴 경우와 비교한다. |

**점검** · 계수를 법 $q$로 줄이는 일과 다항식 차수를 $N$ 미만으로 줄이는 일을 각각 설명할 수 있는가?

## 02 · From Vectors to Ciphertexts

**5–8주** · 벡터가 다항식과 암호문으로 바뀌는 흐름을 파악하고 첫 실험을 실행한다.

| 주차 | 주제 | 과제와 결과물 |
| --- | --- | --- |
| 05 | Roots of Unity and Cyclotomic Polynomials | $X^4+1$의 근을 복소평면에 그리고 켤레쌍을 표시한다. $N$이 2의 거듭제곱일 때 $X^N+1$과 원분다항식의 관계를 정리한다. |
| 06 | Lattices, LWE and Ring-LWE | 격자 기저와 정수 선형결합을 복습한다. LWE와 Ring-LWE에 등장하는 벡터, 다항식, 오차를 표로 비교한다. |
| 07 | CKKS Workflow | Microsoft SEAL의 C++ 예제를 빌드한다. 키 생성부터 인코딩, 암호화, 연산, 복호화, 디코딩까지 함수 이름과 데이터 형식을 그림에 표시한다. |
| 08 | First Experiment | 공식 예제의 설정을 사용해 $1.25$와 $0.4$를 각각 암호화하고 곱한다. 디코딩한 값과 $0.5$의 절대 오차를 기록한다. |

**점검** · 인코딩과 암호화는 각각 무엇을 입력받아 무엇을 출력하는가? 암호문을 계산하는 쪽에 비밀키가 필요한 단계가 있는가?

## 03 · Encoding and Precision

**9–12주** · 선형대수학을 활용해 슬롯과 다항식의 관계를 이해하고 오차를 단계별로 관찰한다.

| 주차 | 주제 | 과제와 결과물 |
| --- | --- | --- |
| 09 | Canonical Embedding | $N=4$에서 다항식을 네 근에 대입한다. 같은 계산을 행렬과 계수 벡터의 곱으로 표현한다. |
| 10 | Packing and Slots | 켤레대칭을 이용해 복소수 두 개를 네 평가값으로 확장한다. NumPy로 역변환한 계수가 실수에 가까운지 확인한다. |
| 11 | Scale and Rounding | 반올림을 포함한 교육용 인코딩 모형을 만든다. 같은 입력을 서로 다른 세 배율로 변환하고 복원 오차를 그래프로 그린다. |
| 12 | Error Measurement | SEAL에서 같은 입력의 인코딩·디코딩 결과와 암호화·복호화까지 거친 결과를 비교한다. 여러 번 반복해 입력별 최대 절대 오차를 기록한다. |

**점검** · $N=4$ 예제에서 독립적인 복소수 슬롯이 두 개인 이유를 그림으로 설명할 수 있는가? 관찰한 오차와 이론적 상한을 구분할 수 있는가?

## 04 · Homomorphic Operations

**13–16주** · 같은 입력을 유지하면서 각 연산이 바꾸는 값을 추적한다.

| 주차 | 주제 | 과제와 결과물 |
| --- | --- | --- |
| 13 | Addition and Multiplication | 덧셈과 곱셈 전후의 배율, 암호문 구성 요소 수, 복호화 결과를 표로 정리한다. |
| 14 | Relinearization and Key Switching | 곱셈 후 재선형화 전후의 구성 요소 수를 비교하고 평가 키의 역할을 그림으로 설명한다. |
| 15 | Rescaling and Levels | SEAL 예제의 다항식 계산을 따라가며 각 중간값의 배율과 레벨을 기록한다. 서로 다른 항을 더하기 위해 어떤 조정이 필요한지 표시한다. |
| 16 | Rotation and Slot Summation | 첫 네 슬롯에 $[1,2,3,4]$를 넣고 나머지는 0으로 둔다. 왼쪽 회전과 덧셈을 조합해 첫 슬롯에 합계 10을 만든다. 각 단계의 슬롯 값을 검산한다. |

**점검** · 재선형화와 재조정이 각각 바꾸는 값은 무엇인가? 곱셈 횟수가 같아도 연산 순서에 따라 곱셈 깊이가 달라질 수 있는가?

## 05 · Paper Review and Project

**17–20주** · CKKS 원 논문과 직접 작성한 코드를 연결하고, 결과를 재현할 수 있게 공개용 초안을 완성한다.

| 주차 | 주제 | 과제와 결과물 |
| --- | --- | --- |
| 17 | Paper Reading | 원 논문의 서론과 인코딩·연산 부분을 다시 읽는다. 논문 기호, 의미, 대응하는 SEAL 코드, 구현상 차이를 표로 만든다. |
| 18 | Encrypted Squared Distance | 두 벡터를 각각 암호화하고 뺄셈, 제곱, 회전, 덧셈으로 거리의 제곱을 계산한다. 아래 기준 예제로 검산한다. |
| 19 | Evaluation | 같은 설정에서 입력 크기만 바꾼다. 각 조건을 10회 이상 반복해 오차와 시간을 기록하고, 원본 CSV와 그래프를 함께 남긴다. |
| 20 | Research Presentation | 새 빌드 폴더에서 실행 절차를 재검증한다. 논문 리뷰 한 편, 실험 보고서, 10분 발표 자료를 정리한다. |

### Project Specification

벡터 $x=(1,2,3,4)$와 $y=(0,2,1,5)$의 거리의 제곱을 계산한다.

$$
\sum_{i=1}^{4}(x_i-y_i)^2=1+0+4+1=6
$$

- **검산** — 평문 기준값 6과 첫 슬롯의 복호화·디코딩 결과를 비교한다. 두 입력이 같아 정답이 0인 경우도 시험한다.
- **비교 조건** — 두 벡터에 각각 같은 상수 $c$를 곱한다. $c$가 0.1, 1, 10일 때 기준값은 $6c^2$이다. 입력 차원과 암호 설정은 고정한다.
- **측정** — 절대 오차와 암호문 연산 시간을 기록한다. 키 생성, 암호화, 복호화 시간은 연산 시간에서 분리한다. 정답이 0인 경우에는 상대 오차를 계산하지 않는다.
- **재현** — 운영체제, CPU, 라이브러리 버전, 빌드 방식, 입력, 배율, 모듈러스 설정, 반복 횟수를 남긴다. 실습은 공개 예제 설정과 임시 키를 사용하며 비밀키는 저장소에 올리지 않는다.
- **해석** — 예측과 관측이 일치한 점, 달랐던 점, 실험만으로 결론 내릴 수 없는 점을 구분한다.

## Reading Guide

| 시점 | 자료 | 읽을 내용 |
| --- | --- | --- |
| 1–4주 | [Thomas W. Judson, Abstract Algebra](https://judsonbooks.org/abstract-algebra-theory-and-applications/) | 군, 환, 아이디얼, 다항식에 필요한 정의와 예제 |
| 6주 이후 | Ronny Ko, [The Beginner’s Textbook for Fully Homomorphic Encryption](https://fhetextbook.github.io/) | LWE와 Ring-LWE 표기, [CKKS 구조](https://fhetextbook.github.io/CKKSScheme.html) |
| 7–16주 | Microsoft SEAL [CKKS Basics](https://github.com/microsoft/SEAL/blob/main/native/examples/5_ckks_basics.cpp) · [Rotation](https://github.com/microsoft/SEAL/blob/main/native/examples/6_rotation.cpp) | C++ 예제를 한 연산씩 실행하며 중간값 기록 |
| 9–11주 | OpenMined [Encoding Part 1](https://openmined.org/blog/ckks-explained-part-1-simple-encoding-and-decoding/) · [Part 2](https://openmined.org/blog/ckks-explained-part-2-ckks-encoding-and-decoding/) | 다항식 평가와 역변환, 켤레대칭과 반올림 |
| 1주 및 17주 | Cheon, Kim, Kim, Song, [Homomorphic Encryption for Arithmetic of Approximate Numbers](https://doi.org/10.1007/978-3-319-70694-8_15), ASIACRYPT 2017 | 초록과 연구 질문부터 시작해 구현한 연산의 수식으로 돌아오기 |

## Next Topics

20주 과정을 마친 뒤에는 관심에 따라 한 주제를 고른다. 더 깊은 연산이 필요하면 Bootstrapping, 구현 성능에 관심이 있으면 RNS와 NTT, 응용에 관심이 있으면 다항식 근사와 암호화된 데이터 분석으로 이어간다.
