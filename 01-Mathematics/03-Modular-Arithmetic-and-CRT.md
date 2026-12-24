# 03 — Modular Arithmetic and the Chinese Remainder Theorem

[Mathematics](./README.md) · [Integral Domains and Fields](./02-Integral-Domains-and-Fields.md)

## Equivalence Classes and Congruence

반사성, 대칭성, 추이성을 만족하는 관계를 동치관계라고 한다. 정수에서 법 $n$의 합동관계 $a\equiv b\pmod n$은 $n\mid(a-b)$로 정의한다. $a-a=0$, $b-a=-(a-b)$, $a-c=(a-b)+(b-c)$이므로 세 성질을 만족한다.

동치류 $[a]=\{a+kn\mid k\in\mathbb Z\}$는 $a$와 같은 나머지를 갖는 정수들의 집합이다. 서로 다른 동치류들은 겹치지 않으며 전체 정수를 분할한다. 예를 들어 법 5에서는 $[17]=[-8]=[2]$이다.

## Well-defined Operations

$a\equiv a'$이고 $b\equiv b'$이면 다음 두 식의 우변은 각각 $n$의 배수이다.

$$
\begin{aligned}
(a+b)-(a'+b')&=(a-a')+(b-b'),\\
ab-a'b'&=b(a-a')+a'(b-b').
\end{aligned}
$$

따라서 $[a]+[b]=[a+b]$, $[a][b]=[ab]$는 대표원을 바꿔도 같은 동치류를 준다. 이 연산으로 $\mathbb Z/n\mathbb Z$는 가환환이 된다.

일반 나머지는 $0\le r<n$에서 선택한다. 중심 나머지(Centered Residue)는 $-n/2\le r<n/2$에서 선택할 수 있다. 법 17에서 $[15]=[-2]$이고, 이 범위에서의 대표원은 $-2$이다.

## Modular Inverses and the Extended Euclidean Algorithm

$[a]$의 곱셈 역원은 $\gcd(a,n)=1$일 때 존재한다. 역원이 있으면 $ax+ny=1$이 되는 정수 $x,y$가 존재하므로 모든 공약수가 1을 나눈다. 반대로 $\gcd(a,n)=1$이면 베주 항등식으로 그런 $x,y$를 얻으며, 법 $n$에서 $ax\equiv1$이다.

유클리드 알고리즘은 $a=bq+r$에서 $(a,b)$와 $(b,r)$의 공약수가 같다는 성질을 반복한다. 확장 유클리드 알고리즘은 나머지를 원래 두 입력의 정수 결합으로 되돌린다. 예를 들어

$$
43=2\cdot17+9,\qquad17=9+8,\qquad9=8+1
$$

이므로 $1=9-8=2\cdot9-17=2\cdot43-5\cdot17$이다. 따라서 $17^{-1}\equiv-5\equiv38\pmod{43}$이다.

## Finite Field Extensions

$n\ge2$일 때 $\mathbb Z/n\mathbb Z$는 $n$이 소수인 경우에 체이다. 합성수 $n=ab$를 $1<a,b<n$으로 분해하면 $[a][b]=[0]$인 두 영인자가 생긴다.

표수가 $p$인 유한체는 $\mathbb F_p$ 위의 유한 차원 벡터공간이다. 차원이 $m$이면 각 기저 계수에 $p$가지 선택이 있으므로 원소가 $p^m$개이다. 기약다항식 $f$의 차수가 $m$이면 $\mathbb F_p[X]/(f)$가 그러한 체의 예이다.

예를 들어 $X^2+X+1$은 $\mathbb F_2$에서 근이 없는 2차 다항식이라 기약이다. $\alpha=[X]$로 두면 $\mathbb F_4=\{0,1,\alpha,1+\alpha\}$이고 $\alpha^2=\alpha+1$이다. $\alpha(1+\alpha)=1$이므로 $\alpha$와 $1+\alpha$는 서로의 역원이다.

## Chinese Remainder Theorem

법 $m_1,\ldots,m_k\ge2$가 쌍마다 서로소라면 $x\equiv a_i\pmod{m_i}$를 동시에 만족하는 해가 법 $M=\prod_i m_i$에서 유일하다.

$M_i=M/m_i$와 $u_i=M_i^{-1}\bmod m_i$를 구한다. $M_iu_i$는 법 $m_i$에서 1이고 다른 법에서는 0이다. 따라서

$$
x\equiv\sum_i a_iM_iu_i\pmod M
$$

는 각 법에서 원하는 나머지를 준다. 두 해의 차이는 모든 $m_i$의 배수이다. 쌍마다 서로소이므로 그 곱 $M$의 배수이기도 하다.

| System | Calculation | Result |
| --- | --- | --- |
| $x\equiv2\pmod5$, $x\equiv4\pmod7$ | $2(7)(3)+4(5)(3)=102$ | $x\equiv32\pmod{35}$ |
| $x\equiv1\pmod3$, $x\equiv2\pmod4$, $x\equiv3\pmod5$ | $1(20)(2)+2(15)(3)+3(12)(3)=238$ | $x\equiv58\pmod{60}$ |

법이 서로소가 아닌 두 합동식에서는 두 나머지가 법 $\gcd(m,n)$에서 일치해야 해가 존재한다. 해가 존재하면 해의 차이는 두 법의 공배수이므로 해는 법 $\operatorname{lcm}(m,n)$에서 유일하다. 예를 들어 $x\equiv2\pmod6$, $x\equiv5\pmod9$에서 $x=2+6k$를 대입하면 $6k\equiv3\pmod9$이다. $2k\equiv1\pmod3$이므로 $k\equiv2\pmod3$이고, 해는 $x\equiv14\pmod{18}$이다.

## Residue Number System

법 35의 원소를 법 5와 법 7의 나머지 쌍으로 나타내면 덧셈과 곱셈을 각 성분에서 수행할 수 있다. 예를 들어 $23\mapsto(3,2)$, $19\mapsto(4,5)$이고

$$
(3,2)\cdot(4,5)=(12\bmod5,\ 10\bmod7)=(2,3)
$$

이다. CRT로 $2(7)(3)+3(5)(3)=87\equiv17\pmod{35}$를 얻는다. 직접 계산한 $23\cdot19=437\equiv17\pmod{35}$와 일치한다.

RNS 기반 CKKS 구현에서는 같은 원리를 다항식 계수에 적용한다. $Q=\prod_i q_i$에서 서로 다른 소수 $q_i$를 사용하면 법 $Q$의 계수를 소수별 나머지로 표현할 수 있다.
