# Lattice-Based Cryptography & Homomorphic Encryption

[Study Roadmap](./README.md#study-roadmap) · [CKKS 집중 과정](./06-Homomorphic-Encryption/CKKS/CURRICULUM.md)

**32주 · 주 7시간 · 총 224시간**을 기준으로 한다. 현대대수학을 처음 배우는 학습자를 위한 계획이다. 기존 20주 과정과 겹치는 내용은 한 번만 공부한다.

## Two Questions

| 관점 | 질문 | 비교할 대상 |
| --- | --- | --- |
| 수학적 기반 | 원소와 연산을 어떤 구조로 표현할까? | 격자, NTRU의 다항식 환, LWE·Ring-LWE·Module-LWE의 표본 |
| 기능 | 사용자가 마지막에 얻는 결과는 무엇일까? | 공개키 암호화, 키 캡슐화, 서명, 암호문 연산 |

두 관점은 서로 겹친다. 예를 들어 CKKS는 격자 기반 동형암호다. Paillier는 격자 기반이 아니어도 덧셈을 지원하며, 격자 기반인 ML-KEM의 목적은 공유 비밀을 만드는 것이다. 아래 순서는 개념을 익히기 위한 학습 순서다.

## 1 · Mathematics

**1–5주** · [수학 노트](./01-Mathematics/)에 손계산과 검산을 함께 남긴다.

| 주 | 주제 | 이번 주에 완성할 것 |
| --- | --- | --- |
| 01 | Binary Operations, Groups, Rings | 홀수 집합과 2차 이하 다항식의 닫힘성을 확인하고 군·아벨군·환의 조건을 표로 정리한다. |
| 02 | Modular Arithmetic and Fields | 법 7과 법 8에서 곱셈 역원이 있는 원소를 찾고 체와 환의 차이를 설명한다. |
| 03 | Polynomial Rings, Ideals | 다항식 나눗셈에서 몫과 나머지를 구하고 같은 나머지를 갖는 다항식의 차이를 설명한다. |
| 04 | Quotient Rings | 같은 다항식 곱을 $X^4-1$과 $X^4+1$로 각각 줄인다. 부호가 바뀌는 항을 표시하고 Python으로 검산한다. |
| 05 | Roots of Unity | $X^4+1$의 복소근을 그려 켤레쌍을 표시하고 원분다항식과 연결한다. |

**복습 질문** · 1주 차의 다항식 곱셈 문제를 4주 차에 다시 풀면 닫힘성을 어떻게 확보할 수 있을까?

## 2 · Public Keys and Lattices

**6–9주** · [공개키 암호](./04-Public-Key-Cryptography/)와 [격자 기반 암호](./05-Lattice-Based-Cryptography/)에 각각 비교 노트를 작성한다.

| 주 | 주제 | 이번 주에 완성할 것 |
| --- | --- | --- |
| 06 | ElGamal and Paillier | 기본 ElGamal과 Paillier에서 두 암호문을 곱했을 때 평문 쪽에 대응하는 연산을 구분한다. |
| 07 | Lattices and Bases | 평면에서 두 기저 벡터의 정수 선형결합을 그린다. 실수 선형결합으로 얻는 집합과 비교한다. |
| 08 | NTRU | 초기 NTRU 논문의 다항식 표현과 암복호화 흐름을 그린다. 4주 차의 순환 곱셈 예제를 다시 사용한다. |
| 09 | Learning With Errors | LWE 표본에 등장하는 벡터와 스칼라를 구분하고 내적, 모듈러 연산, 오차의 역할을 표시한다. |

**복습 질문** · 결정적인 연산 규칙과 무작위성이 들어가는 단계를 그림에서 구분할 수 있을까?

## 3 · From LWE to Applications

**10–13주** · 세 가지 수학적 표현과 세 가지 응용을 구분한다.

| 주 | 주제 | 이번 주에 완성할 것 |
| --- | --- | --- |
| 10 | Regev Encryption | LWE 표본이 공개키 암호화에 어떻게 쓰이는지 송신자와 수신자의 관점에서 그린다. |
| 11 | Ring-LWE | 정수 벡터의 내적과 다항식 몫환의 곱셈을 비교한다. 계수 벡터와 다항식 표현을 나란히 쓴다. |
| 12 | Module-LWE and ML-KEM | 다항식을 성분으로 갖는 벡터와 행렬을 그린다. FIPS 203에서 키 생성·캡슐화·역캡슐화의 입출력을 확인한다. |
| 13 | ML-DSA and Signatures | FIPS 204의 서명·검증 흐름을 정리한다. 메시지 전달, 공유 비밀 생성, 서명 검증에 각각 필요한 기능을 고른다. |

**복습 질문** · LWE는 어떤 수학적 문제이고, Regev 암호와 ML-KEM은 각각 어떤 기능을 제공할까?

## 4 · Homomorphic Encryption

**14–18주** · [동형암호 노트](./06-Homomorphic-Encryption/)에 방식별 평문 공간, 지원 연산, 복호화 결과를 정리한다.

| 주 | 주제 | 이번 주에 완성할 것 |
| --- | --- | --- |
| 14 | Gentry and Bootstrapping | 부분 동형암호, 깊이가 제한된 동형 계산, 완전동형암호를 구분한다. 부트스트래핑의 목적을 한 장으로 설명한다. |
| 15 | BFV | Microsoft SEAL 공식 예제를 빌드한다. 작은 정수 연산의 복호화 결과와 평문 모듈러 연산 결과를 비교한다. |
| 16 | BGV | 같은 정수 계산을 BGV로 다시 실행하고 모듈러스 전환 전후의 레벨과 복호화 결과를 기록한다. |
| 17 | GSW | GSW 논문의 도입부를 읽고 행렬 형태의 암호문과 곱셈 아이디어를 개념도로 그린다. |
| 18 | FHEW and TFHE | 논리 게이트나 조회표를 계산하는 예제를 읽는다. 비트 판정과 벡터 합산에서 편리한 표현을 비교한다. |

**복습 질문** · 평문 법이 7이면 $5+4$를 계산한 뒤 2가 나오는 이유는 무엇일까? 이 현상과 실수의 근사 오차는 어떻게 다를까?

## 5 · CKKS

**19–28주** · [CKKS 실습 설명](./06-Homomorphic-Encryption/CKKS/CURRICULUM.md)의 7–16주 과제를 순서대로 활용한다.

| 주 | 주제 | 이번 주에 완성할 것 |
| --- | --- | --- |
| 19 | CKKS Workflow | CKKS 원 논문 초록을 읽고 SEAL 예제에서 인코딩, 암호화, 연산, 복호화, 디코딩을 찾는다. |
| 20 | First Experiment | $1.25$와 $0.4$를 각각 암호화해 곱하고 복호화·디코딩 결과와 $0.5$를 비교한다. |
| 21 | Canonical Embedding | 다항식을 네 복소근에서 평가한 결과를 행렬과 계수 벡터의 곱으로 나타낸다. |
| 22 | Packing and Slots | 켤레대칭, 슬롯, 역변환의 관계를 작은 수치 예제로 확인한다. |
| 23 | Scale and Rounding | Python으로 배율을 바꾸며 반올림 오차를 시각화한다. |
| 24 | Precision | 인코딩만 거친 경우와 암복호화까지 거친 경우의 오차를 같은 입력으로 비교한다. |
| 25 | Addition and Multiplication | 연산 전후의 배율과 암호문 구성 요소 수를 기록한다. |
| 26 | Relinearization and Key Switching | 재선형화 전후의 차이를 기록하고 키 전환과의 관계를 설명한다. |
| 27 | Rescaling and Levels | 재조정 전후의 배율과 레벨을 추적한다. 16주 차 BGV 실험과 비교한다. |
| 28 | Rotations and Summation | 네 슬롯에 담은 값을 회전과 덧셈으로 합산하고 평문 기준값과 비교한다. |

**복습 질문** · CKKS에서 복호화한 값과 디코딩한 값은 어떻게 다를까? 곱셈 후 각각 어떤 단계가 필요했을까?

## 6 · Comparative Project

**29–32주** · [논문 리뷰](./07-Paper-Reviews/)와 재현 가능한 실험 보고서 한 편을 완성한다.

| 주 | 주제 | 이번 주에 완성할 것 |
| --- | --- | --- |
| 29 | Paper Review | CKKS 원 논문의 핵심 식과 SEAL 코드를 연결한다. BFV·BGV와 결과 해석이 달라지는 부분을 짚는다. |
| 30 | Common Baseline | 아래 정수 계산을 BFV, BGV, CKKS에서 수행한다. 우선 각 좌표를 따로 암호화해 한 좌표씩 검산한다. |
| 31 | Precision and Timing | CKKS에 소수 입력을 추가한다. 조건별로 10회 이상 반복하고 연산 시간과 오차의 분포를 기록한다. |
| 32 | Reproduction and Talk | 실행 환경과 명령을 기록하고 새 빌드에서 재현한다. 10분 동안 암호 선택의 근거, 결과, 한계를 발표한다. |

### Common Baseline

벡터 $x=(1,2,3,4)$와 $y=(0,2,1,5)$를 각각 암호화한 뒤 거리의 제곱을 계산한다.

$$
\sum_{i=1}^4(x_i-y_i)^2=1+0+4+1=6
$$

| 방식 | 결과를 판정하는 방법 |
| --- | --- |
| BFV, BGV | 평문 모듈러스 $t>6$인 공식 예제 설정에서 결과가 법 $t$로 6과 일치하는지 확인한다. |
| CKKS | 디코딩한 실수와 6의 절대 오차를 구한다. 두 벡터에 모두 0.1을 곱한 경우에는 기준값 0.06과 비교한다. |

좌표별 계산과 슬롯을 묶은 계산은 따로 기록한다. 입력, 라이브러리 버전, 파라미터, 반복 횟수, 시간 측정 범위를 명시한다. 서로 다른 설정에서 얻은 시간으로 방식 전체의 속도 순위를 매기지 않는다.

## Weekly Routine

한 주에 읽기 2시간, 손계산과 그림 2시간, 실습 2시간, 복습과 GitHub 정리 1시간을 배정한다. 노트에는 영어 제목과 전문 용어를 쓰고 한국어로 핵심 질문, 내 풀이, 검산 결과, 남은 의문을 기록한다. 실습에는 공개 예제와 임시 키를 사용하고 비밀키를 저장소에 올리지 않는다.

## Reading Guide

- **1–5주** · [Judson, Abstract Algebra](https://judsonbooks.org/abstract-algebra-theory-and-applications/)에서 군, 환, 아이디얼과 다항식을 찾아 읽는다.
- **6–11주** · [동형암호 강의 노트](https://users-cs.au.dk/orlandi/crycom/6-HomomorphicEncryption.pdf), [초기 NTRU 논문](https://www.ntru.org/f/hps98.pdf), [Ronny Ko의 동형암호 교재](https://fhetextbook.github.io/)를 참고한다.
- **12–13주** · [FIPS 203 ML-KEM](https://csrc.nist.gov/pubs/fips/203/final)과 [FIPS 204 ML-DSA](https://csrc.nist.gov/pubs/fips/204/final)의 개요와 알고리즘 입출력을 비교한다.
- **14–18주** · [Gentry의 FHE 논문](https://research.ibm.com/publications/fully-homomorphic-encryption-using-ideal-lattices), [GSW 논문](https://courses.csail.mit.edu/6.857/2021/files/Gentry-Sahai-Waters13.pdf), [OpenFHE의 방식별 개요](https://openfhe-development.readthedocs.io/en/latest/index.html)를 읽는다.
- **15–32주 실습** · Microsoft SEAL의 [BFV](https://github.com/microsoft/SEAL/blob/main/native/examples/1_bfv_basics.cpp), [BGV](https://github.com/microsoft/SEAL/blob/main/native/examples/4_bgv_basics.cpp), [CKKS](https://github.com/microsoft/SEAL/blob/main/native/examples/5_ckks_basics.cpp) 예제를 같은 환경에서 실행한다.
- **19주와 29주** · [CKKS 원 논문](https://doi.org/10.1007/978-3-319-70694-8_15)을 두 번 읽는다. 먼저 연구 질문을 정리하고 두 번째에 구현과 대조한다.
