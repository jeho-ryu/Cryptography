# 02 — Integral Domains and Fields

[Mathematics](./README.md) · [01 — Abstract Algebra Review](./01-Abstract-Algebra.md)

정역은 $1\ne0$인 곱셈 항등원을 갖고 영인자가 없는 가환환이다. 체는 $1\ne0$인 곱셈 항등원을 갖고 모든 0이 아닌 원소가 곱셈 역원을 갖는 가환환이다.

## Exercise 1 — Classification

| Structure | Ring | Commutative ring | Integral domain | Field |
| --- | --- | --- | --- | --- |
| $\mathbb Z$ | Yes | Yes | Yes | No |
| $\mathbb Z_{11}$ | Yes | Yes | Yes | Yes |
| $\mathbb Z_{12}$ | Yes | Yes | No | No |
| $\mathbb Q$ | Yes | Yes | Yes | Yes |
| $\mathbb C$ | Yes | Yes | Yes | Yes |

$\mathbb Z_{12}$에서는 $3\cdot4=0$이므로 영인자가 존재한다.

## Exercise 2 — Zero Divisors and Units

법 12에서 $a$가 가역원일 필요충분조건은 $\gcd(a,12)=1$이다. 따라서 가역원은 $\{1,5,7,11\}$이고 0이 아닌 영인자는 $\{2,3,4,6,8,9,10\}$이다.

| Zero divisor | Nonzero annihilating element |
| --- | --- |
| 2 | 6 |
| 3 | 4 |
| 4 | 3 |
| 6 | 2 |
| 8 | 3 |
| 9 | 4 |
| 10 | 6 |

각 쌍의 곱은 법 12에서 0이다.

$5^2=25\equiv1\pmod{12}$이고 $7^2=49\equiv1\pmod{12}$이므로 $5^{-1}=5$, $7^{-1}=7$이다.

## Exercise 3 — Prime Fields

**Claim.** $n\ge2$일 때 $\mathbb Z_n$이 체이면 $n$은 소수이다.

대우를 증명한다. $n$이 합성수이면 $1<a,b<n$인 정수 $a,b$가 존재하여 $n=ab$이다. $\mathbb Z_n$에서 $a,b$는 0이 아니지만 $ab\equiv0\pmod n$이다. 따라서 영인자가 존재한다.

모든 체는 정역이므로 $\mathbb Z_n$은 체일 수 없다. 역방향은 $p$가 소수일 때 $\gcd(a,p)=1$과 베주 항등식을 통해 모든 0이 아닌 원소의 역원이 존재함을 보이면 된다.

## Exercise 4 — Square Roots of Unity

정역 $R$에서 $x^2=1$이면

$$
(x-1)(x+1)=0.
$$

영인자가 없으므로 $x-1=0$ 또는 $x+1=0$이다. 따라서 해는 $x=1$ 또는 $x=-1$이다. 표수가 2이면 이 두 원소가 일치한다.

법 8에서 직접 검산하면

| $x$ | $x^2\bmod8$ |
| --- | --- |
| 0 | 0 |
| 1 | 1 |
| 2 | 4 |
| 3 | 1 |
| 4 | 0 |
| 5 | 1 |
| 6 | 4 |
| 7 | 1 |

따라서 해는 $\{1,3,5,7\}$이다. 예를 들어 $x=3$이면 $\mathbb Z_8$에서 $(3-1)(3+1)=2\cdot4=0$이고 두 인수 모두 0이 아니다.

## Next Topics

[Modular Arithmetic and the Chinese Remainder Theorem](./03-Modular-Arithmetic-and-CRT.md)에서 동치류 연산, 확장 유클리드 알고리즘, 유한 확장체와 CRT를 다룬다.
