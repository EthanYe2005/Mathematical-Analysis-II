# 数学分析 II 期末复习笔记 (Mathematical Analysis II Review Notes)

![LaTeX](https://img.shields.io/badge/LaTeX-Compiled-008080?logo=latex)
![Course](https://img.shields.io/badge/Course-Mathematical_Analysis-blue)
![University](https://img.shields.io/badge/University-RUC-red)

## 📝 简介 (Introduction in Chinese)

本仓库包含《数学分析 II》课程的期末 LaTeX 复习笔记。内容主要聚焦于期中考试之后的核心模块：数列项级数、函数项级数以及 Fourier 级数。

笔记融合了国内数学分析经典教材的精华，参考书目包括北大《数学分析》（黄皮书）、中科大史纪怀《数学分析教程》以及谢惠民的《数学分析习题课讲义》。笔记不仅梳理了核心的敛散性判别法则、一致收敛定理，还收录了大量经典的证明题与计算题（如幂级数求和、Fourier 级数展开），是期末备考和考研复习的优质速查讲义。

## 📖 About This Repository (Introduction in English)

This repository contains comprehensive LaTeX review notes for the **Mathematical Analysis II** course, focusing specifically on the latter half of the semester: series of numbers, sequences and series of functions, and Fourier series.

Synthesized from classic Chinese mathematical analysis textbooks (including those by Peking University, Shi Jihuai from USTC, and Xie Huimin), the notes provide a rigorous summary of convergence tests, uniform convergence properties, and power series expansions. It also features carefully selected calculation examples and proof exercises, making it an excellent resource for final exam preparation.

## 📚 核心内容结构 (Table of Contents)

笔记主要包含以下几个核心模块：

1. **数列项级数 (Series of Numbers)**
   * Cauchy 收敛准则与基本性质
   * 正项级数的敛散性判别法（比较判别法、根值/比值判别法等）
   * 绝对收敛与条件收敛及其性质
2. **函数项级数与幂级数 (Sequences and Series of Functions)**
   * 函数列与函数项级数的**一致收敛** (Uniform Convergence) 及判别法
   * 一致收敛下的极限交换（连续性、逐项求导、逐项积分）
   * 幂级数的收敛半径 (Radius of Convergence) 与和函数求解
3. **Fourier 级数 (Fourier Series)**
   
   * 周期为 $2\pi$ 及一般周期 $2T$ 的 Fourier 级数展开
   * 奇偶函数的正弦/余弦级数展开
   * 经典题型计算与 Parseval 等式的应用

## 🛠️ 如何编译 (How to Compile)

本笔记使用 LaTeX 编写，调用了 `ctexart` 文类，并使用 `tcolorbox` 实现了各个定理与例题的模块化高亮排版。

强烈建议使用 **XeLaTeX** 进行编译，以确保中文字体与数学宏包的完美兼容：

1. 克隆本仓库到本地：
   `git clone https://github.com/YourUsername/YourMathAnalysisRepo.git`

2. 使用你偏好的 LaTeX 编辑器（如 TeXstudio, VS Code + LaTeX Workshop, 或 Overleaf）。

3. 选择 **XeLaTeX** 作为编译引擎编译主文件（如 `数分2期末复习.tex`）。

## 🤝 贡献与反馈 (Feedback & Contributions)

数学分析的级数部分涉及大量的角标变换、极限计算与复杂的放缩技巧。如果你在阅读笔记的过程中发现了任何笔误（Typo），或者对某道经典证明题有更巧妙的解法，非常欢迎提交 **Issue** 讨论，或者直接发起 **Pull Request** 帮我完善！