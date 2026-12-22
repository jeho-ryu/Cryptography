# Week 01 — Abstract Algebra Review

[Mathematics](./README.md) · [Curriculum](../CURRICULUM.md)

## 1. Binary Operation

집합 $S$ 위의 이항연산은 $*:S\times S\to S$인 함수이다. 모든 입력 쌍의 결과가 다시 $S$에 속해야 한다.

홀수 집합 $S=\{2k+1\mid k\in\mathbb Z\}$에서 두 원소 $a=2m+1$, $b=2n+1$을 선택하면

$$
a+b=2(m+n+1),\qquad a-b=2(m-n)
$$

이므로 덧셈과 뺄셈의 결과는 짝수이다. 곱셈 결과는

$$
ab=2(2mn+m+n)+1\in S
$$

이다. 따라서 홀수 집합은 곱셈에 대해 닫혀 있다.

## 2. Group and Abelian Group

군 $(G,*)$은 닫힘성, 결합법칙, 양쪽 항등원, 모든 원소의 양쪽 역원을 만족한다. 교환법칙까지 성립하면 아벨군이다.

### Worked Example

$\mathbb Z$에서 $a*b=a+b+1$을 정의한다.

- **Closure** — $a+b+1\in\mathbb Z$.
- **Associativity** — $(a*b)*c=a*(b*c)=a+b+c+2$.
- **Identity** — $a+e+1=a$에서 $e=-1$.
- **Inverse** — $a+b+1=-1$에서 $b=-a-2$.
- **Commutativity** — $a+b+1=b+a+1$.

따라서 이 구조는 아벨군이다.

항등원이 두 개라면 $e_1=e_1*e_2=e_2$이다. 한 원소 $a$의 두 역원 $b,c$가 있다면 $b=b*(a*c)=(b*a)*c=c$이다. 항등원과 역원은 각각 유일하다.

## 3. Subgroup and Cyclic Group

군 $G$의 공집합이 아닌 부분집합 $H$가 모든 $a,b\in H$에 대해 $ab^{-1}\in H$를 만족하면 $H\le G$이다. 덧셈군에서는 조건이 $a-b\in H$가 된다.

예를 들어 $3m-3n=3(m-n)\in3\mathbb Z$이므로 $3\mathbb Z\le\mathbb Z$이다.

순환군은 한 생성원 $g$에 대해 $G=\langle g\rangle=\{g^k\mid k\in\mathbb Z\}$로 표현되는 군이다. 원소의 위수는 $g^n=e$인 최소 양의 정수 $n$이며, 그런 정수가 없으면 무한 위수를 갖는다.

법 7 곱셈군에서

| Generator candidate | Successive powers starting at exponent 0 | Order |
| --- | --- | --- |
| 2 | 1, 2, 4, 1 | 3 |
| 3 | 1, 3, 2, 6, 4, 5, 1 | 6 |

따라서 3은 $\mathbb Z_7^\times$의 생성원이다.

## 4. Ring and Commutative Ring

환 $R$은 덧셈에 대한 아벨군을 이루고, 곱셈의 닫힘성과 결합법칙 및 양쪽 분배법칙을 만족한다. 곱셈의 교환법칙까지 만족하면 가환환이다. 여기서는 곱셈 항등원의 존재를 별도로 명시한다.

| Structure | Ring | Commutative | Multiplicative identity |
| --- | --- | --- | --- |
| $\mathbb Z$ | Yes | Yes | 1 |
| $3\mathbb Z$ | Yes | Yes | None |
| $M_2(\mathbb R)$ | Yes | No | $I_2$ |

분배법칙과 덧셈 역원으로 $a0=0$을 증명할 수 있다. $a(0+0)=a0+a0=a0$에 $a0$의 덧셈 역원을 더하면 된다.

## 5. Connection to Polynomial Quotient Rings

차수가 2 이하인 실계수 다항식은 덧셈에 대해 닫혀 있지만 일반적인 곱셈에서는 $X^2\cdot X^2=X^4$가 된다.

나중에 몫환 $\mathbb Z[X]/(X^N+1)$을 배우면 관계 $X^N=-1$을 이용해 곱셈 결과의 차수를 $N$ 미만으로 줄일 수 있다.

예를 들어 $R=\mathbb Z_7[X]/(X^4+1)$에서

$$
\begin{aligned}
(1+X^3)(2+X^2)
&=2+X^2+2X^3+X^5\\
&=2-X+X^2+2X^3\\
&=2+6X+X^2+2X^3.
\end{aligned}
$$

두 번째 줄에서는 $X^5=-X$, 세 번째 줄에서는 계수를 법 7로 계산했다. 이 두 종류의 나머지 연산을 4주 차에 몫환의 정의로 설명한다.

## 6. Self-check

- [ ] $\mathbb Z$ 위의 $a*b=a+b+2$에 대해 군의 공리와 항등원, 역원을 구한다.
- [ ] $4\mathbb Z$가 $(\mathbb Z,+)$의 부분군임을 증명한다.
- [ ] $\mathbb Z_{11}^\times$에서 2의 위수와 생성원 여부를 구한다.
- [ ] $M_2(\mathbb R)$이 가환환인지 두 행렬의 곱으로 판단한다.
- [ ] 위의 다항식 곱셈에서 $X^4-1$을 사용할 때 결과를 다시 계산한다.

## Reference

- [T. W. Judson, Abstract Algebra: Theory and Applications](https://judsonbooks.org/abstract-algebra-theory-and-applications/)
