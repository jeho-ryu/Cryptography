# Cryptography

A collection of study notes, mathematical foundations, implementations, and research paper reviews in cryptography.

## Overview

암호학을 공부하면서 수식이 실제 코드에서 어떻게 쓰이는지 기록합니다.
공개키 암호론에서 배운 내용을 복습하고, 대칭키 암호부터 격자 기반 암호와 동형암호까지 학습 범위를 넓혀 갑니다.

## Current Focus

**CKKS · Approximate Homomorphic Encryption**

> 두 실수를 암호화한 뒤 곱하고 복호화하면, 원래 두 수의 곱과 얼마나 차이가 날까?

이 질문을 출발점으로 CKKS가 실수를 표현하는 방식과 연산 과정에서 생기는 근사 오차를 공부합니다.
같은 입력으로 평문 연산과 암호문 연산을 비교하고, 배율(Scale)을 바꿨을 때 오차가 어떻게 달라지는지 실험할 계획입니다.

## Study Roadmap

아래 항목은 앞으로 작성할 노트입니다. 노트를 완성할 때마다 해당 항목에 링크를 추가합니다.

| Topic | Questions |
| --- | --- |
| Mathematics | 다항식 몫환(Polynomial Quotient Ring)에서 곱셈 결과를 어떻게 정리할까? |
| Classical Cryptography | 치환 암호(Substitution Cipher)와 전치 암호(Transposition Cipher)는 문자를 각각 어떻게 바꿀까? |
| Symmetric-Key Cryptography | 블록 암호(Block Cipher)로 한 블록보다 긴 메시지를 어떻게 처리할까? |
| Public-Key Cryptography | 공개키 암호화(Public-Key Encryption)와 전자서명(Digital Signature)에서 각 키는 어떤 역할을 할까? |
| Lattice-Based Cryptography | LWE의 벡터 내적과 Ring-LWE의 다항식 곱셈은 어떻게 다를까? |
| Homomorphic Encryption | CKKS에서 곱셈 후 배율이 어떻게 변하고, 재조정(Rescaling)은 어떤 역할을 할까? |

## Paper Reviews

논문마다 연구 질문, 핵심 아이디어, 직접 확인한 예제, 더 공부할 점을 정리합니다.

## References

먼저 읽을 논문은 CKKS를 처음 제안한 논문입니다.

- Jung Hee Cheon, Andrey Kim, Miran Kim, and Yongsoo Song. [Homomorphic Encryption for Arithmetic of Approximate Numbers](https://doi.org/10.1007/978-3-319-70694-8_15). ASIACRYPT 2017.
