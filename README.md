# Cryptography

A collection of study notes, mathematical foundations, implementations, and research paper reviews in cryptography.

## Overview

암호학을 공부하면서 수식이 실제 코드에서 어떻게 쓰이는지 기록합니다.
공개키 암호론에서 배운 내용을 복습하고, 대칭키 암호부터 격자 기반 암호와 동형암호까지 학습 범위를 넓혀 갑니다.

## Current Focus

**[32주 통합 커리큘럼](./CURRICULUM.md) · Lattice-Based Cryptography & Homomorphic Encryption**

> 격자 기반 암호는 어떤 일을 할 수 있을까? 암호문으로 계산하려면 어떤 방식이 적합할까?

NTRU와 LWE 계열의 수학적 표현을 살펴보고, 키 캡슐화와 전자서명의 역할을 구분합니다.
동형암호에서는 같은 계산을 BFV, BGV, [CKKS](./06-Homomorphic-Encryption/CKKS/)로 수행하고 결과의 의미와 오차를 비교합니다.

## Study Roadmap

각 주제의 링크를 열면 학습 계획을 볼 수 있습니다. 폴더 번호는 정렬 순서입니다.
CKKS를 공부할 때는 [다항식 몫환](./01-Mathematics/#polynomial-quotient-rings)과 [Ring-LWE](./05-Lattice-Based-Cryptography/#ring-lwe)를 먼저 살펴봅니다.

| Topic | Questions |
| --- | --- |
| [Mathematics](./01-Mathematics/) | 다항식 몫환(Polynomial Quotient Ring)에서 곱셈 결과를 어떻게 정리할까? |
| [Classical Cryptography](./02-Classical-Cryptography/) | 치환 암호(Substitution Cipher)와 전치 암호(Transposition Cipher)는 문자를 각각 어떻게 바꿀까? |
| [Symmetric-Key Cryptography](./03-Symmetric-Key-Cryptography/) | 블록 암호(Block Cipher)로 한 블록보다 긴 메시지를 어떻게 처리할까? |
| [Public-Key Cryptography](./04-Public-Key-Cryptography/) | 공개키 암호화(Public-Key Encryption)와 전자서명(Digital Signature)에서 각 키는 어떤 역할을 할까? |
| [Lattice-Based Cryptography](./05-Lattice-Based-Cryptography/) | LWE의 벡터 내적과 Ring-LWE의 다항식 곱셈은 어떻게 다를까? |
| [Homomorphic Encryption](./06-Homomorphic-Encryption/) | CKKS에서 곱셈 후 배율이 어떻게 변하고, 재조정(Rescaling)은 어떤 역할을 할까? |

## Paper Reviews

[논문 리뷰 목록](./07-Paper-Reviews/)에 연구 질문, 핵심 아이디어, 직접 확인한 예제, 더 공부할 점을 정리합니다.

## References

CKKS 원 논문과 [주제별 읽기 자료](./CURRICULUM.md#reading-guide)를 함께 참고합니다.

- Jung Hee Cheon, Andrey Kim, Miran Kim, and Yongsoo Song. [Homomorphic Encryption for Arithmetic of Approximate Numbers](https://doi.org/10.1007/978-3-319-70694-8_15). ASIACRYPT 2017.
