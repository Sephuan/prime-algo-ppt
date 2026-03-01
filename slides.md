---
theme: seriph
background: https://cover.sli.dev
title: 素数算法全解析
info: |
  大一算法答辩：素数
  从试除法到欧拉筛与 Miller-Rabin
class: text-center
drawings:
  persist: false
transition: slide-left
mdc: true
duration: 10min
---

# 素数算法的演进

从试除法到欧拉线性筛，再到 Miller-Rabin 大数判定

<div class="pt-12">
  <span class="text-xl op50">汇报人：[你的姓名] · [你的班级]</span>
</div>

<div @click="$slidev.nav.next" class="mt-6 py-1" hover:bg="white op-10">
  按空格键开始 <carbon:arrow-right />
</div>

<!--
各位老师好，我选择的答辩题目是素数。
素数在数论和计算机科学中是最基础的概念之一。
今天我将展示三种不同场景下的素数算法，以及它们的原理和复杂度分析。
-->

---
layout: default
---

# 目录

本次答辩共分为以下几个部分，涵盖了素数问题从基础到进阶的完整知识链条。

<div class="columns-3 gap-6 mt-6 text-xs leading-6 [&_li]:break-inside-avoid [&_ol]:list-disc [&_ol]:pl-4 [&_li_ol]:pl-3">
  <Toc minDepth="1" maxDepth="2" />
</div>

---

# 1. 素数的定义

素数（Prime Number）是指大于 1 的自然数中，除了 1 和它本身之外没有其他因数的数。

<v-click>

**形式化定义**：

$$
p \text{ 是素数} \iff p > 1 \text{ 且 } \forall\, d \in [2, p-1],\ p \bmod d \neq 0
$$

</v-click>

<v-click>

**前 20 个素数**：

$$
2,\ 3,\ 5,\ 7,\ 11,\ 13,\ 17,\ 19,\ 23,\ 29,\ 31,\ 37,\ 41,\ 43,\ 47,\ 53,\ 59,\ 61,\ 67,\ 71
$$

</v-click>

<v-click>

**核心问题**：给定一个自然数 $N$，如何高效地判断它是否为素数？或者如何高效地找出 $1$ 到 $N$ 之间的所有素数？

</v-click>

<!--
素数是数论的基石。
接下来我们围绕两个核心问题展开讨论：单点判断和区间筛选。
-->

---

# 2. 试除法：单点判断

## 原理

如果 $N = a \times b$，那么 $a$ 和 $b$ 中必有一个 $\le \sqrt{N}$。因此只需要从 $2$ 枚举到 $\sqrt{N}$，检查是否存在因数即可。

<v-click>

## 代码

```cpp {all|3|4|all}
bool is_prime(int n) {
    if (n < 2) return false;
    for (int i = 2; (long long)i * i <= n; i++)
        if (n % i == 0) return false;
    return true;
}
```

</v-click>

<!--
这里使用 i*i <= n 代替 i <= sqrt(n)，避免浮点误差。
强制转换 long long 是为了防止 i*i 溢出。
-->

---

# 2. 试除法：复杂度与适用范围

<div grid="~ cols-2 gap-8">
<div>

<v-click>

## 时间复杂度

单次查询 $O(\sqrt{N})$

</v-click>

<v-click>

## 空间复杂度

$O(1)$，不需要额外空间

</v-click>

<v-click>

## 适用范围

- 判断**单个数**是否为素数
- $N \le 10^{14}$ 时可在 1 秒内完成单次判断
- $\sqrt{10^{14}} = 10^7$，约 $10^7$ 次运算

</v-click>

</div>
<div>

<v-click>

## 局限性

如果要求筛出 $1$ 到 $N$ 的**所有素数**：

$$
\text{总运算次数} \approx \sum_{i=2}^{N} \sqrt{i} \approx O(N\sqrt{N})
$$

当 $N = 10^7$ 时：

$$
10^7 \times \sqrt{10^7} \approx 3 \times 10^{10}
$$

这远超 $10^8$ 的运算量上限，**必然超时**。

因此我们需要"筛法"来解决批量问题。

</v-click>

</div>
</div>

---

# 3. 埃拉托斯特尼筛法：原理

## 核心思想

不再逐个判断，而是反向操作：**用已知的素数去剔除它的所有倍数**。

<v-click>

## 算法流程

1. 初始时，所有数都标记为"未筛"。
2. 从 $i = 2$ 开始扫描，如果 $i$ 未被筛掉，则 $i$ 是素数。
3. 将 $i$ 的所有倍数 $2i, 3i, 4i, \dots$ 标记为合数。
4. 继续扫描下一个未被筛掉的数，重复步骤 2-3。

</v-click>

---

## 筛选演示（1~15）

<div class="grid grid-cols-5 gap-3 text-center text-2xl font-mono mt-4">
  <span class="op30">1</span>
  <span v-mark.circle.green="1">2</span>
  <span v-mark.circle.green="3">3</span>
  <span :class="$clicks >= 2 ? 'line-through op40 text-red-400' : ''">4</span>
  <span v-mark.circle.green="5">5</span>
  <span :class="$clicks >= 2 ? 'line-through op40 text-red-400' : ''">6</span>
  <span v-mark.circle.green="5">7</span>
  <span :class="$clicks >= 2 ? 'line-through op40 text-red-400' : ''">8</span>
  <span :class="$clicks >= 4 ? 'line-through op40 text-red-400' : ''">9</span>
  <span :class="$clicks >= 2 ? 'line-through op40 text-red-400' : ''">10</span>
  <span v-mark.circle.green="5">11</span>
  <span :class="$clicks >= 2 ? 'line-through op40 text-red-400' : ''">12</span>
  <span v-mark.circle.green="5">13</span>
  <span :class="$clicks >= 2 ? 'line-through op40 text-red-400' : ''">14</span>
  <span :class="$clicks >= 4 ? 'line-through op40 text-red-400' : ''">15</span>
</div>

<div class="mt-6 text-sm">
  <div v-click="1" class="text-green-500">① 最小未标记数 <b>2</b> → 标记为素数</div>
  <div v-click="2" class="text-red-400">② 划掉 2 的倍数：4, 6, 8, 10, 12, 14</div>
  <div v-click="3" class="text-green-500">③ 最小未标记数 <b>3</b> → 标记为素数</div>
  <div v-click="4" class="text-red-400">④ 划掉 3 的倍数：9, 15</div>
  <div v-click="5" class="text-green-500">⑤ 剩余未划掉的 5, 7, 11, 13 均为素数</div>
</div>

---

# 3. 埃氏筛法：代码与复杂度

<div grid="~ cols-2 gap-8">
<div>

## 代码

```cpp {all|4|5-7|all}
int primes[N], cnt;
bool st[N];
void sieve(int n) {
    for (int i = 2; i <= n; i++) {
        if (!st[i]) {
            primes[cnt++] = i;
            for (int j = i + i; j <= n; j += i)
                st[j] = true;
        }
    }
}
```

</div>
<div>

<v-click>

## 时间复杂度

$$
O(N \log \log N)
$$

接近线性，但不是严格线性。

</v-click>

<v-click>

### 空间复杂度

$O(N)$，需要一个布尔数组。

</v-click>

<v-click>

## 适用范围

- $N \le 10^7$ 时表现良好
- $N = 10^8$ 时可能较慢，取决于常数

</v-click>

</div>
</div>

---

# 3. 埃氏筛法：重复筛选问题

## 关键缺陷

埃氏筛中，一个合数可能被**多个不同的质因数**反复标记。

<v-click>

以数字 $30$ 为例：

| 操作 | 说明 |
| --- | --- |
| $i=2$ 时，$2 \times 15 = 30$ | 被 2 筛掉 ✓ |
| $i=3$ 时，$3 \times 10 = 30$ | 被 3 重复筛掉 ✗ |
| $i=5$ 时，$5 \times 6 = 30$ | 被 5 重复筛掉 ✗ |

</v-click>

---

<v-click>

$30$ 被筛了 3 次，其中 2 次是浪费。当 $N$ 很大时，这些冗余操作累积起来会显著拖慢速度。

</v-click>

<v-click>

**目标**：能否让每个合数**只被筛一次**？答案是欧拉线性筛。

</v-click>

---

# 4. 欧拉线性筛：原理

##### 核心规则

###### 每个合数**只被它的最小质因数筛掉**，从而保证每个数只被访问一次。

<v-click>

##### 与埃氏筛的区别

| | 埃氏筛 | 欧拉筛 |
| --- | --- | --- |
| 谁来筛 | 素数 $p$ 去筛自己的倍数 | 每个数 $i$ 去乘已有素数表 |
| 筛的方式 | $p, 2p, 3p, \dots$ | $i \times p_0,\ i \times p_1, \dots$ |
| 停止条件 | 枚举到 $n$ | 遇到 $i \% p_j == 0$ 立即停止 |
| 结果 | 合数可能被多次标记 | 每个合数只被标记一次 |

</v-click>

<v-click>

这个"停止条件"就是欧拉筛的灵魂。接下来看代码。

</v-click>

---

# 4. 欧拉线性筛：代码

```cpp {all|5|6|7|8|all}
int primes[N], cnt;
bool st[N];
void euler_sieve(int n) {
    for (int i = 2; i <= n; i++) {
        if (!st[i]) primes[cnt++] = i;
        for (int j = 0; primes[j] <= n / i; j++) {
            st[primes[j] * i] = true;
            if (i % primes[j] == 0) break;
        }
    }
}
```

<v-click>

#### **逐行说明**：

- **第 5 行**：如果 $i$ 没有被之前的数筛掉，那么 $i$ 是素数，加入素数表。
- **第 6 行**：无论 $i$ 是素数还是合数，都用 $i$ 乘以当前素数表中的每个素数。
- **第 7 行**：将乘积标记为合数。
- **第 8 行**：<span v-mark.underline.red="2">如果 $i$ 能被 $\text{primes}[j]$ 整除，立即停止内层循环。</span>

</v-click>

---

# 4. 欧拉线性筛：break 的解释

## 为什么 `i % primes[j] == 0` 时要 break？

<v-click>

当 $i \% \text{primes}[j] == 0$ 时，说明 $\text{primes}[j]$ 是 $i$ 的最小质因数。

</v-click>

<v-click>

如果此时不停止，继续用 $\text{primes}[j+1]$ 去乘 $i$，得到的合数 $X = i \times \text{primes}[j+1]$，它的最小质因数不是 $\text{primes}[j+1]$，而是更小的 $\text{primes}[j]$。

</v-click>

<v-click>

因此 $X$ 不应该由当前的 $i$ 来筛，而应该留给将来某个更大的 $i'$（使得 $X = i' \times \text{primes}[j]$）来筛。

</v-click>

---

##### **举例**：$i = 4$，素数表为 $\{2, 3\}$。

<v-click>

| 操作 | 结果 |
| --- | --- |
| $4 \times 2 = 8$，标记 8 | $4 \% 2 == 0$，触发 break |
| $4 \times 3 = 12$？ | **不执行**。12 的最小质因数是 2，它将由 $i=6$ 时 $6 \times 2 = 12$ 来筛 |

</v-click>

---

# 4. 欧拉线性筛：复杂度与适用范围

<div grid="~ cols-2 gap-8">
<div>

<v-click>

### 时间复杂度

$$
O(N)
$$

每个合数只被标记一次，严格线性。

</v-click>

<v-click>

### 空间复杂度

$O(N)$，需要布尔数组 `st[]` 和整数数组 `primes[]`。

</v-click>

</div>
<div>

<v-click>

### 适用范围

- $N \le 10^7$：完全无压力
- $N \le 10^8$：约 0.5 秒内完成
- $N > 10^8$：受内存限制（`bool st[1e9]` 需要 1GB）

</v-click>

<v-click>

### 使用场景

- 预处理出 $1$ 到 $N$ 内的所有素数
- 顺带求积性函数（如欧拉函数 $\phi$、莫比乌斯函数 $\mu$）
- 预处理每个数的最小质因数，用于 $O(\log N)$ 分解质因数

</v-click>

</div>
</div>

---
level: 2
---

# 4. 代码演进：Magic Move

从埃氏筛到欧拉筛的代码变化过程。

````md magic-move {lines: true}
```cpp {*|5-8}
// 埃氏筛：素数去筛自己的倍数
int primes[N], cnt;
bool st[N];
void sieve(int n) {
    for (int i = 2; i <= n; i++) {
        if (!st[i]) {
            primes[cnt++] = i;
            for (int j = i + i; j <= n; j += i)
                st[j] = true;
        }
    }
}
```

```cpp {*|5-9|8}
// 欧拉筛：每个数去乘素数表
int primes[N], cnt;
bool st[N];
void euler_sieve(int n) {
    for (int i = 2; i <= n; i++) {
        if (!st[i]) primes[cnt++] = i;
        for (int j = 0; primes[j] <= n / i; j++) {
            st[primes[j] * i] = true;
            if (i % primes[j] == 0) break;
        }
    }
}
```
````

---

# 5. 三种算法对比

| 算法 | 时间复杂度 | 空间复杂度 | 适用范围 | 使用场景 |
| --- | --- | --- | --- | --- |
| 试除法 | $O(\sqrt{N})$ | $O(1)$ | $N \le 10^{14}$ | 判断单个数 |
| 埃氏筛 | $O(N \log \log N)$ | $O(N)$ | $N \le 10^7$ | 区间筛选（简单实现） |
| 欧拉筛 | $O(N)$ | $O(N)$ | $N \le 10^8$ | 区间筛选（最优） |

<v-click>

当 $N$ 超过 $10^8$ 时，无论是空间还是时间，筛法都无法胜任。如果需要判断一个 $10^{18}$ 级别的数是否为素数，需要使用完全不同的方法：**Miller-Rabin 素性测试**。

</v-click>

---

# 6. Miller-Rabin 素性测试：背景

## 问题

给定一个数 $N$（$N$ 最大可达 $10^{18}$），判断它是否为素数。

<v-click>

## 为什么传统方法失效

- **试除法**：$\sqrt{10^{18}} = 10^9$，约需 $10^9$ 次运算，刚好在超时边缘，且无法批量使用。
- **筛法**：$10^{18}$ 个元素的数组无法开辟，直接不可行。

</v-click>

<v-click>

### 解决思路

不再"逐个检查因数"，而是利用数论性质进行**概率性检验**。如果一个数通过了多轮检验，就可以高概率（甚至 100%）断定它是素数。

</v-click>

---

# 6. Miller-Rabin：数学基础

##### 费马小定理

若 $p$ 是素数，且 $\gcd(a, p) = 1$，则：

$$
a^{p-1} \equiv 1 \pmod{p}
$$

<v-click>

如果 $a^{n-1} \not\equiv 1 \pmod{n}$，则 $n$ **一定不是素数**。

</v-click>

<v-click>

##### 二次探测定理

若 $p$ 是素数，且 $x^2 \equiv 1 \pmod{p}$，则 $x$ 只能是 $1$ 或 $p - 1$。

**推导**：$x^2 - 1 \equiv 0 \Rightarrow (x-1)(x+1) \equiv 0 \pmod{p}$。因为 $p$ 是素数，它必须整除 $(x-1)$ 或 $(x+1)$。

</v-click>

<v-click>

##### 如果在计算过程中发现 $x^2 \equiv 1$ 但 $x \neq 1$ 且 $x \neq n-1$，则 $n$ **一定是合数**。

</v-click>

---

# 6. Miller-Rabin：算法流程

## 步骤

<v-click>

**1. 分解**：将 $n - 1$ 写成 $d \times 2^s$ 的形式（$d$ 为奇数）。

</v-click>

<v-click>

**2. 选底数**：取一个基底 $a$，计算 $x = a^d \bmod n$。

</v-click>

<v-click>

**3. 连续平方**：对 $x$ 做 $s$ 次平方，观察序列 $a^d, a^{2d}, a^{4d}, \dots, a^{n-1}$。

</v-click>

<v-click>

**4. 检查**：在平方过程中，如果出现 $x^2 \equiv 1$ 但 $x \neq 1$ 且 $x \neq n-1$，则判定为合数。

</v-click>

<v-click>

**5. 确定性**：对于 $N < 2^{64}$，只需选取以下 12 个底数即可保证 100% 正确：

$$
a \in \{2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37\}
$$

</v-click>

---

# 6. Miller-Rabin：代码（上）

快速幂与单次测试函数。使用 `__int128` 防止乘法溢出。

```cpp {all|2-3|8-9|11-15|all}
typedef long long ll;
typedef __int128 lll;
ll qpow(ll a, ll b, ll mod) {
    ll res = 1; a %= mod;
    for (; b; b >>= 1) {
        if (b & 1) res = (lll)res * a % mod;
        a = (lll)a * a % mod;
    }
    return res;
}
bool mr_test(ll n, ll a) {
    if (qpow(a, n - 1, n) != 1) return false;
    ll d = n - 1;
    while (d % 2 == 0) {
        d /= 2;
        ll x = qpow(a, d, n);
        if (x == n - 1) return true;
        if (x != 1) return false;
    }
    return true;
}
```

---

# 6. Miller-Rabin：代码（下）

主判断函数，遍历所有底数。

```cpp {all|3-4|6-9|all}
bool is_prime(ll n) {
    if (n < 2) return false;
    if (n == 2 || n == 3 || n == 5 || n == 7) return true;
    if (n % 2 == 0 || n % 3 == 0) return false;
    static const ll A[] =
        {2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37};
    for (ll a : A) {
        if (n == a) return true;
        if (!mr_test(n, a)) return false;
    }
    return true;
}
```
---

## Miller-Rabin 复杂度与适用范围

<v-click>

| 项目 | 说明 |
| --- | --- |
| 时间复杂度 | $O(k \log^2 N)$，$k$ 为底数个数（此处 $k=12$） |
| 空间复杂度 | $O(1)$ |
| 适用范围 | $N \le 2^{64} \approx 1.8 \times 10^{19}$ |
| 使用场景 | 判断单个大数是否为素数；Pollard-Rho 分解的前置步骤 |

</v-click>

---

# 7. 经典例题：洛谷 P3383

## 题目描述

给定范围 $N$（$1 \le N \le 10^8$），进行 $Q$ 次询问（$1 \le Q \le 10^6$），每次询问第 $k$ 小的素数。

<a href="https://www.luogu.com.cn/problem/P3383" target="_blank" class="px-4 py-2 rounded bg-blue-500 text-white text-sm inline-block mt-2 no-underline hover:bg-blue-600">
  打开洛谷 P3383 题目页面 →
</a>

<v-click>

## 思路分析

1. $N = 10^8$，需要预处理出 $10^8$ 以内的所有素数。
2. 埃氏筛的复杂度为 $O(N \log \log N)$，在该范围下可能偏慢。
3. 欧拉筛的复杂度为 $O(N)$，是最稳妥的选择。
4. 预处理完成后，每次询问直接访问 `primes[k-1]`，单次查询 $O(1)$。

</v-click>

---

# 7. 经典例题：完整代码

```cpp
#include <cstdio>
const int N = 1e8 + 10;
int primes[6000010], cnt;
bool st[N];
void euler_sieve(int n) {
    for (int i = 2; i <= n; i++) {
        if (!st[i]) primes[cnt++] = i;
        for (int j = 0; primes[j] <= n / i; j++) {
            st[primes[j] * i] = true;
            if (i % primes[j] == 0) break;
        }
    }
}
int main() {
    int n, q; scanf("%d%d", &n, &q);
    euler_sieve(n);
    while (q--) {
        int k;
        scanf("%d", &k);
        printf("%d\n", primes[k - 1]);
    }
    return 0;
}
```

---

# 8. 算法选择流程图

###### 根据问题的 $N$ 的范围和需求，选择对应的素数算法。

```mermaid {scale: 0.6}
graph TD
    S[开始：需要处理素数问题] --> Q1{需要判断单个数？}
    Q1 -->|是| Q2{N 的范围？}
    Q2 -->|N 小于 1e14| T[试除法 O 根号 N]
    Q2 -->|N 大于 1e14| MR[Miller-Rabin O k log2 N]
    Q1 -->|否：需要区间筛选| Q3{N 的范围？}
    Q3 -->|N 小于 1e7| ER[埃氏筛 O N loglog N]
    Q3 -->|N 小于 1e8| EU[欧拉筛 O N]
    Q3 -->|N 大于 1e8| X[无法直接筛选]
```

---

# 9. 总结与应用

<div grid="~ cols-3 gap-4" class="text-center mt-8">

<v-click>

<div class="p-4 border border-gray-300 rounded">

<div class="text-3xl mb-2">试除法</div>

$O(\sqrt{N})$ / $O(1)$

<div class="text-xs mt-2">单个数判断</div>

$N \le 10^{14}$

</div>

</v-click>

<v-click>

<div class="p-4 border border-gray-300 rounded">

<div class="text-3xl mb-2">欧拉筛</div>

$O(N)$ / $O(N)$

<div class="text-xs mt-2">区间筛选（最优）</div>

$N \le 10^{8}$

</div>

</v-click>

<v-click>

<div class="p-4 border border-blue-400 rounded bg-blue-50 dark:bg-blue-900/20">

<div class="text-3xl mb-2">Miller-Rabin</div>

$O(k\log^2 N)$ / $O(1)$

<div class="text-xs mt-2">大数判定</div>

$N \le 10^{18}$

</div>

</v-click>

</div>

<v-click>

#### 延伸应用 {.mt-1}

- **质因数分解**：欧拉筛记录最小质因数后，可 $O(\log N)$ 分解
- **积性函数**：线性筛可顺带求欧拉函数 $\phi(n)$、莫比乌斯函数 $\mu(n)$
- **RSA 加密**：生成大素数是公钥加密体系的核心步骤

</v-click>

---
layout: center
class: text-center
---

# 感谢聆听，请批评指正

<div class="mt-10 op60">
  Q & A
</div>
