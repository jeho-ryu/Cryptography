# 05 — Roots of Unity and Cyclotomic Polynomials

[Mathematics](./README.md) · [Polynomial Rings and Quotient Rings](./04-Polynomial-Rings-and-Quotient-Rings.md)

## Complex Numbers

0이 아닌 복소수 $z=a+bi$는 절댓값 $r=\sqrt{a^2+b^2}$와 편각 $\theta$를 이용해 $z=re^{i\theta}$로 쓸 수 있다. 오일러 공식에 의해 $e^{i\theta}=\cos\theta+i\sin\theta$이다. 복소수를 곱하면 절댓값은 곱해지고 편각은 더해진다.

$$
(re^{i\theta})^n=r^ne^{in\theta}
$$

예를 들어 $-1+i=\sqrt{2}\,e^{3\pi i/4}$이므로 $(-1+i)^4=4e^{3\pi i}=-4$이다.

## Roots of Unity

$z^n=1$을 만족하는 복소수를 $n$차 단위근이라고 한다. 절댓값은 1이고 편각은 $2\pi k/n$이므로 서로 다른 근은 $\zeta^k$로 표현된다. 여기서 $\zeta=e^{2\pi i/n}$이고 $0\le k<n$이다.

원시 $n$차 단위근(Primitive Root of Unity)은 곱셈 위수가 정확히 $n$인 단위근이다. $(\zeta^k)^m=1$일 조건은 $n\mid km$이다. 이를 만족하는 최소 양의 정수 $m$은 $n/\gcd(n,k)$이다. 따라서 $\gcd(n,k)=1$일 때 $\zeta^k$는 원시 단위근이다.

예를 들어 $n=12$이면 원시 단위근의 지수는 $1,5,7,11$이다. 그 개수는 오일러 피 함수의 값 $\varphi(12)=4$와 같다.

## Cyclotomic Polynomials

$n$번째 원분다항식은 원시 $n$차 단위근을 각각 한 번씩 근으로 갖는 최고차항 계수 1의 다항식이다.

$$
\Phi_n(X)=\prod_{\substack{1\le k\le n\\ \gcd(k,n)=1}}(X-e^{2\pi ik/n})
$$

원시 단위근의 개수는 $\varphi(n)$이므로 $\deg\Phi_n=\varphi(n)$이다. $X^n-1$의 근을 위수별로 묶으면 다음 인수분해를 얻는다.

$$
X^n-1=\prod_{d\mid n}\Phi_d(X)
$$

실제로 위수가 $d$인 원소 $z$가 $z^n=1$을 만족하면 $n=qd+r$에서 $z^r=1$이다. $0\le r<d$이고 $d$가 최소 양의 지수이므로 $r=0$이다. 반대로 $d\mid n$이면 모든 원시 $d$차 단위근은 $z^n=1$을 만족한다.

이 인수분해로 원분다항식의 계수가 정수임을 귀납적으로 확인할 수 있다. $\Phi_1=X-1$에서 시작한다. $n$의 진약수에 대응하는 원분다항식의 곱은 정수 계수이고 최고차항의 계수가 1이다. $X^n-1$을 이 곱으로 나누면 나머지는 0이고 몫 $\Phi_n$의 계수도 정수이다.

## Powers of Two

$N=2^s$이면 $2N$의 양의 약수 중 $N$의 약수가 아닌 수는 $2N$뿐이다. 따라서

$$
X^{2N}-1=(X^N-1)\Phi_{2N}(X)=(X^N-1)(X^N+1)
$$

이고 $\Phi_{2N}(X)=X^N+1$이다. 예를 들어 $X^4+1=\Phi_8(X)$이고 $X^8+1=\Phi_{16}(X)$이다.

$N=6$에서는 12의 약수 중 6의 약수가 아닌 수가 4와 12이다. 따라서

$$
X^6+1=\Phi_4(X)\Phi_{12}(X)=(X^2+1)(X^4-X^2+1).
$$

## Evaluation and Slotwise Multiplication

$\mathbb R[X]/(X^N+1)$에서 $[f]=[g]$이면 $f-g=h(X)(X^N+1)$인 다항식 $h$가 존재한다. 따라서 $z^N=-1$인 복소수 $z$에서 $f(z)=g(z)$이다. 각 근에서의 평가값은 대표원 선택에 무관하다.

실수 계수 다항식은 $f(\overline z)=\overline{f(z)}$를 만족한다. $N$이 짝수이면 $X^N+1$의 근들은 $N/2$개의 켤레쌍으로 묶인다. 각 쌍에서 한 근의 평가값을 알면 다른 값도 정해진다.

예를 들어 $X^4+1$의 근 중 $z_0=e^{i\pi/4}$와 $z_1=e^{3\pi i/4}$를 선택한다. $f=1+X^2$, $g=2+X^2$를 곱한 뒤 $X^4=-1$을 적용하면 나머지는 $r=1+3X^2$이다.

| Root | $f(z)$ | $g(z)$ | $f(z)g(z)$ | $r(z)$ |
| --- | --- | --- | --- | --- |
| $z_0$ | $1+i$ | $2+i$ | $1+3i$ | $1+3i$ |
| $z_1$ | $1-i$ | $2-i$ | $1-3i$ | $1-3i$ |

일반적으로 $fg=h(X)(X^N+1)+r$이므로 각 근에서 $r(z)=f(z)g(z)$이다. 이 성질이 CKKS에서 슬롯별 곱셈을 이해하는 출발점이다.

이 예제는 실수 계수 다항식을 사용한다. 법 $q$의 계수환에서는 상수 $q$와 0이 같은 원소이므로 정수 대표원을 그대로 복소수로 평가하면 대표원에 따라 값이 달라질 수 있다.
