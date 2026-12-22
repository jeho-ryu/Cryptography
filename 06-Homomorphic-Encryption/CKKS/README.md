# CKKS

[Homomorphic Encryption](../) · [Paper Reviews](../../07-Paper-Reviews/)

## Study Plan

[32주 통합 과정](../../CURRICULUM.md)을 기준으로 공부합니다. 19–28주 실습은 [기존 CKKS 집중 과정](./CURRICULUM.md)의 7–16주 설명을 활용합니다.

- [ ] **Encoding and Decoding** — 실수 벡터를 다항식으로 표현하고 다시 읽는 과정을 정리한다.
- [ ] **Encryption and Decryption** — 인코딩과 암호화의 입력과 출력을 구분한다.
- [ ] **Addition and Multiplication** — 두 연산 전후의 배율(Scale)을 기록한다.
- [ ] **Rescaling** — 배율을 조정하기 전과 후의 복호화 결과를 비교한다.

## First Experiment

> $1.25 \times 0.4$를 암호문으로 계산하면 결과가 $0.5$에 얼마나 가까울까?

먼저 인코딩 후 바로 디코딩한 값으로 입력의 오차를 확인합니다.
이후 두 암호문을 곱하고 복호화와 디코딩을 거쳐 얻은 결과를 $y$라고 두고, 절대 오차 $|y-0.5|$를 기록합니다.
실험 노트에는 사용한 라이브러리와 버전, 배율, 계산 결과를 함께 남깁니다.
