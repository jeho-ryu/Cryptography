# Homomorphic Encryption

[Study Roadmap](../README.md#study-roadmap)

[32주 통합 과정](../CURRICULUM.md) 중 6주에는 부분 동형암호를, 14주부터는 여러 연산을 조합하는 방식을 공부한다.

## Before CKKS

- [ ] **ElGamal and Paillier** — 평문에서 각각 곱셈과 덧셈이 어떻게 대응하는지 정리한다.
- [ ] **Gentry** — 부트스트래핑이 필요한 이유를 설명한다.
- [ ] **BFV and BGV** — 정수 모듈러 연산 결과를 공식 예제로 검산한다.
- [ ] **GSW, FHEW and TFHE** — 행렬을 이용한 연산과 논리 게이트 평가 방식을 살펴본다.

## CKKS

[CKKS 학습 계획](./CKKS/)에서 실수의 표현과 근사 오차를 다룹니다.
이론 노트와 해당 실험 코드는 같은 주제 폴더에 두고, 논문을 읽으며 정리한 내용은 [Paper Reviews](../07-Paper-Reviews/)에 연결합니다.

## Comparative Project

- [ ] [벡터 거리의 제곱](../CURRICULUM.md#common-baseline)을 BFV, BGV, CKKS로 계산하고 결과를 비교한다.
