# Markdown 内嵌 LaTeX 数学公式示例文档
## 一、行内公式（嵌入文字中）
使用单个美元符号 `$ 公式 $` 包裹，公式和文字同行。

1. 一元一次方程：$ax + b = 0 \quad (a \neq 0)$
2. 圆周率近似值：$\pi \approx 3.1415926$
3. 求和简写：数列前 $n$ 项和 $S_n = \sum_{i=1}^n a_i$
4. 欧拉常数：$e^{i\pi} + 1 = 0$，被称为最美数学公式

## 二、块级独立公式（居中单独成行）
使用双美元符号 `$$ 公式 $$` 包裹，公式单独居中显示，适合复杂公式。

### 1. 一元二次方程求根公式
$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$

### 2. 定积分公式
$$
\int_{a}^{b} f(x) dx = F(b) - F(a)
$$

### 3. 级数展开（自然指数）
$$
e^x = \sum_{n=0}^{\infty} \frac{x^n}{n!} = 1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \dots
$$

### 4. 矩阵行列式
$$
A = \begin{vmatrix}
1 & 2 & 3 \\
4 & 5 & 6 \\
7 & 8 & 9
\end{vmatrix}
$$

### 5. 偏微分方程（波动方程）
$$
\frac{\partial^2 u}{\partial t^2} = c^2 \frac{\partial^2 u}{\partial x^2}
$$

## 三、常用 LaTeX 数学符号示例
### 上下标
- 下标：$x_1, y_{n+1}$
- 上标：$x^2, e^{2x}$

### 根号、分式
- 平方根：$\sqrt{2}$，开三次方：$\sqrt[3]{8}$
- 简单分式：$\frac{1}{2}$，复杂分式：$\dfrac{x^2 + 1}{x - 1}$

### 求和、乘积、极限
$$
\lim_{x \to \infty} \prod_{k=1}^n \left(1 + \frac{1}{k}\right) = \sum_{k=1}^\infty \frac{1}{k^2}
$$

### 希腊字母
小写：$\alpha,\beta,\gamma,\delta,\theta,\lambda,\mu,\sigma,\omega$
大写：$\Gamma,\Delta,\Theta,\Lambda,\Sigma,\Omega$

### 集合符号
$A \cup B,\ A \cap B,\ x \in A,\ \emptyset,\ \forall,\ \exists$

## 四、多行对齐公式（align 环境）
部分编辑器支持 `aligned` 实现多行等号对齐：
$$
\begin{aligned}
f(x) &= x^2 + 2x + 1 \\
&= (x + 1)^2
\end{aligned}
$$