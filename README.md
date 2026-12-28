<p align="center"><img width="100%" src="./assets/mika-lattice.svg" alt="Mika — the lattice of ℤ[√−5] with the point 1 + √−5 highlighted"></p>

<h1 align="center">Mika</h1>
<p align="center">独立研究者 · Independent researcher<br>数论与形式化证明 · Number theory and formal proofs</p>

<p align="center">
  <a href="https://github.com/Mikasama0619/AI-Mathematics-Achievements">成果库 · Archive</a>　｜　
  <a href="https://github.com/Mikasama0619/AI-Mathematics-Achievements/tree/main/original-theorems">独立研究 · Research</a>　｜　
  <a href="https://github.com/Mikasama0619/AI-Mathematics-Achievements/blob/main/catalog/papers.md">论文溯源 · Sources</a>
</p>

从初中开始，家里人用暴力逼我学数学。后来有很长一段时间，光是看到一道方程、一行公式，我心里就会发怵，甚至还没来得及看清题目在问什么。

工作以后，我开始在下班后和 AI 一起读证明。这一次，我可以自己决定学什么、学多久。哪一步没看懂，就停下来，换个例子再试。慢慢地，我发现自己会为了一道感兴趣的题，主动坐下来研究好几个小时。

现在，找到一个反例之后，我最想追问的是，**这样的例子究竟有多少？**

When I was in middle school, members of my family used violence to force me to study math. For a long time afterward, just seeing an equation or a line of mathematical notation filled me with dread, even before I had a chance to read the question.

Years later, I started exploring proofs with AI after work. This time, I could choose what to study and how long to spend on it. If a step puzzled me, I could pause and try another example. Gradually, I found myself spending hours on a problem simply because I wanted to know the answer.

These days, when I find a counterexample, my first question is **how many more are there?**

## 从一个反例到五项定理 · From one example to five theorems

在 $\mathbb Z[\sqrt{-5}]$ 中，**5 = 2 + 3**。这里的 2 和 3 都不可约，却都不是素元。再看范数的奇偶性，就会发现 5 无法写成两个素元之和。

In $\mathbb Z[\sqrt{-5}]$, **5 is a sum of two irreducibles but cannot be a sum of two prime elements**. Every prime element has odd norm, so a sum of two prime elements has even norm. The norm of 5 is 25.

[从 2 和 3 开始 · The first example](https://github.com/Mikasama0619/AI-Mathematics-Achievements/blob/main/goldbach/lean/Conjectures/Goldbach/AntZneg5TwoThreeIrreducibleNotPrime.lean)　→　[无穷反例族 · An infinite family](https://github.com/Mikasama0619/AI-Mathematics-Achievements/blob/main/goldbach/lean/Conjectures/Goldbach/AntZneg5OddClassInfiniteIrreducibleSums.lean)　→　[一般情形 · General case](https://github.com/Mikasama0619/AI-Mathematics-Achievements/tree/main/independent/algebraic-number-theory/quadratic-gap)

### 虚二次整环中的加法表示 · Additive representations

对正整数 $d$，记 $G_d(X)$ 为 $\mathbb Z[\sqrt{-d}]$ 中范数不超过 $X$、能写成两个不可约元之和却不能写成两个素元之和的元素个数。

For each positive integer $d$, I count distinct elements with this property up to norm $X$. There are infinitely many **exactly when $d \ge 3$**. For each such fixed $d$, the count satisfies

$
G_d(X) \ge C_d \frac{X}{\log X} \qquad (C_d>0,\ X\text{ sufficiently large}).
$

| Lean 4 | 结论 · Result |
|:--|:--|
| [classification](https://github.com/Mikasama0619/AI-Mathematics-Achievements/blob/main/independent/algebraic-number-theory/quadratic-gap/QuadraticGap.lean#L342) | 无限性的充要条件 · Infinitude iff $d \ge 3$ |
| [finiteBound](https://github.com/Mikasama0619/AI-Mathematics-Achievements/blob/main/independent/algebraic-number-theory/quadratic-gap/QuadraticGap.lean#L186) | 统一计数 · $G_d((n+2)^2) \ge \pi(n)-1$ |
| [quantitative](https://github.com/Mikasama0619/AI-Mathematics-Achievements/blob/main/independent/algebraic-number-theory/quadratic-gap/QuadraticGap.lean#L217) | 显式估计 · $G_d((n+2)^2) \ge n\log 2/\log n-1$ for $n \ge 4$ |
| [realBound](https://github.com/Mikasama0619/AI-Mathematics-Achievements/blob/main/independent/algebraic-number-theory/quadratic-gap/QuadraticGap.lean#L235) | 实数范围 · $G_d(X) \ge \sqrt X\log 2/(4\log X)$ for $X \ge 36$ |
| [linearBound](https://github.com/Mikasama0619/AI-Mathematics-Achievements/blob/main/independent/algebraic-number-theory/quadratic-gap/QuadraticGap.lean#L666) | 固定参数加强界 · $G_d(X) \gg_d X/\log X$ |

后四项均假设 $d \ge 3$。这五项定理由我和 AI 协作完成，数学优先权仍在考证。

The last four bounds assume $d \ge 3$. I developed these results with AI assistance. All five passed Lean checks. Mathematical priority remains open.

[核验记录 · Verification](https://github.com/Mikasama0619/AI-Mathematics-Achievements/actions/runs/51985148416)　·　[公理依赖 · Axioms](https://github.com/Mikasama0619/AI-Mathematics-Achievements/blob/main/independent/algebraic-number-theory/quadratic-gap/audit.txt)　·　[文献与原创性 · Literature and priority](https://github.com/Mikasama0619/AI-Mathematics-Achievements/blob/main/original-theorems/linearBound-priority.md)

## 研究经历与代表作 · Selected work

我参与 Goldbach Proofs 社区的形式化工作，做过引理证明、反例构造，也参与过多模块证明的整合与复核。下列链接记录了各版本的来源和验证范围。

Through Goldbach Proofs, I have worked on individual lemmas, counterexamples and larger collaborative formalizations. Each project links to its sources and verification history.

**01　[Fermat–Catalan · (2, 3, 7)](https://github.com/Mikasama0619/AI-Mathematics-Achievements/tree/main/goldbach/frontier-proofs/L-goldbach-fct-cube7/)**

我参与证明了三种加法排列下的显式上界。对两两互素且均大于 1 的整数，若三个幂中一个等于另两个之和，则

$
\max(x^2,y^3,z^7)\le 902{,}576{,}261{,}010{,}649.
$

I contributed to this explicit bound for all three additive arrangements. The platform accepted the proof after compilation and independent kernel replay of all 128 modules. [Statement and attribution](https://github.com/Mikasama0619/AI-Mathematics-Achievements/blob/main/catalog/papers.md#pss)

**02　[多项式哥德巴赫问题 · Polynomial Goldbach](https://github.com/Mikasama0619/AI-Mathematics-Achievements/blob/main/goldbach/lean/Conjectures/Goldbach/AntOkpolyPollackEqualDegreeTwoIrreducibles.lean)**

对任意数域的整数环，每个非常数多项式都能写成两个与它同次数的不可约多项式之和。该版本已获平台验收。

I formalized the number-field case of [Paul Pollack’s Theorem 1](https://github.com/Mikasama0619/AI-Mathematics-Achievements/blob/main/catalog/papers.md#pollack). Both irreducible summands retain the degree of the original polynomial.

**03　[陈氏定理的显式下界 · An explicit Chen bound](https://github.com/Mikasama0619/AI-Mathematics-Achievements/tree/main/goldbach/frontier-proofs/L-goldbach-alpoge-liu-chen-explicit-large-range/)**

在广义黎曼猜想前提下，对不小于 $4 \times 10^{18}$ 的偶数，研究 $R_2(N) \ge N/(1000\log^2 N)$。这是本地核验的条件性结果。

My local formalization covers the large-range inequality in [Yilin Liu’s Theorem 1.1](https://github.com/Mikasama0619/AI-Mathematics-Achievements/blob/main/catalog/papers.md#chen). GRH remains an explicit hypothesis.

**04　[算术级数中的素数 · Primes in arithmetic progressions](https://github.com/Mikasama0619/AI-Mathematics-Achievements/tree/main/goldbach/frontier-proofs/L-goldbach-maynard-2025-fixed-residue-11over21-convenient-divisors/)**

对带有适当大小因子的模数，第一项估计的指数从下方逼近 $11/21$。第二项例外集估计的参数范围更窄。

My research snapshot studies two estimates related to [James Maynard’s work](https://github.com/Mikasama0619/AI-Mathematics-Achievements/blob/main/catalog/papers.md#maynard). It records local compilation and axiom checks. The platform accepted a different contributor’s version.

---

**继续阅读 · Explore the archive**　[数学主题 · Subjects](https://github.com/Mikasama0619/AI-Mathematics-Achievements/blob/main/catalog/topics.md)　·　[官方验收 · Accepted](https://github.com/Mikasama0619/AI-Mathematics-Achievements/blob/main/catalog/accepted.md)　·　[多模块项目 · Projects](https://github.com/Mikasama0619/AI-Mathematics-Achievements/tree/main/goldbach/frontier-proofs)

欢迎指出遗漏的前提、相关文献或更简洁的证明。  
I welcome corrections, references to related work and shorter proofs.
