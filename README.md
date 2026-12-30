# Underwater Vessel Noise Challenge — research write-up

<p align="center">
  <a href="https://awesome639.github.io/repos.html"><img src="https://img.shields.io/badge/Repo%20map-13%20public-3D6BFF?style=flat-square" alt="Repo map"></a>
  <a href="https://awesome639.github.io/"><img src="https://img.shields.io/badge/Site-awesome639.github.io-12D6C4?style=flat-square" alt="Site"></a>
  <a href="https://github.com/AWEsome639"><img src="https://img.shields.io/badge/Profile-AWEsome639-2C5BFF?style=flat-square" alt="Profile"></a>
</p>

<p align="center">
  <img src="https://aka.doubaocdn.com/s/kMVnUauTYR" width="100%" alt="水面之下的多条叠加光波">
</p>

<p align="center">
  <img src="https://aka.doubaocdn.com/s/95NNdAsUNQ" width="100%" alt="几层错开悬浮的水面，最下层波纹里一段泛薄荷绿光">
</p>

Bias, not variance: recovering the hidden target moments of added-vessel noise
and the value of a single constant shift.

## Files
- `WRITEUP-v3.pdf` — the research write-up (8 pages)
- `uw_reproduce.ipynb` — reproducibility notebook. It re-derives every
  non-learned number in the write-up, but it needs the competition data
  (`dataset/sa_full/acoustics/`, `dataset/Test.csv`, …) and the committed
  reference artifacts (`out/*.csv`, `const_points.json`), which are **not**
  redistributed in this repository — so it does not run from a fresh clone.
  Dependencies: `pip install -r requirements.txt`. Run it from inside the
  original project checkout (the directory holding `dataset/` and `out/`),
  or point the `UW_ROOT` environment variable at that checkout. The only
  randomness is the monthly bootstrap, seeded (`BOOT_SEED = 0`), so a run
  with the same inputs is deterministic.

## Result in one line
Using the three reported constant-prediction baselines (0.10 / 0.1494 / 0.25) we reverse-solve the hidden
target moments **m_y = 0.1301, s_y = 0.2090** (residual < 1e-9). Since score = 1 - RMSE, shifting a prediction
by d changes the squared error by 2d(m_p - m_y) + d^2, so the optimal shift d* = m_y - m_p is model-agnostic;
its sign follows the bias direction — here m_p = 0.2438 > m_y, so d* = -0.1137 (shift down). The submitted
shift moved the output mean from 0.2438 to 0.1335 (an applied shift of -0.1103 rather than the full -0.1137;
whether clipping or rounding accounts for the difference is not recorded) and raised the public score from
0.7889 to **0.7950** (+0.0061). Note the notebook records a best public score of 0.795607712, which does not
match 0.7950 at the shown precision, so the two figures appear to come from different submissions or rounding
conventions and still need reconciling. The constant ceiling implied by the same moments is 1 - s_y = 0.7910.

## 结论的适用边界

- **成立的前提**：目标矩能从已报告的三个常数基线反解出来，且提交的只是一个常数平移。这时 d* 只取决于均值差，跟模型无关。
- **不成立的地方**：一旦预测不再是一个常数，平移只改变均值，改不了逐点误差的结构，这条推论就不再等于最优。
- **还悬着的一处**：正文写 +0.0061 到 0.7950，notebook 记 0.795607712，两个数还没对齐；差额来自哪次提交或哪种舍入，留给下一次核对。

## 三个常数，反解出两个矩（三步）

1. **先看清抛物线的形状。** 常数预测 c 的平方误差只有两项：`(c - m_y)^2 + s_y^2`。c 一旦等于 m_y，第二项之外全部归零，所以这条抛物线的顶点纵坐标就是 s_y^2，横坐标就是 m_y。
2. **三个点定一条抛物线。** 已报告的三个基线 0.10 / 0.1494 / 0.25 各对应一个 score，换成 MSE 后落在同一条抛物线上；三点定一条抛物线，顶点横坐标解得 m_y = 0.1301，纵坐标开方得 s_y = 0.2090，残差 < 1e-9。
3. **平移只看均值。** score = 1 - RMSE，整体平移 d 后平方误差变化是 `2d(m_p - m_y) + d^2`，对 d 求导置零得 d* = m_y - m_p。这一步里模型完全不出现，所以它跟模型无关——换任何模型，只要预测均值还是 0.2438，最优平移就是 -0.1137。

<p align="center">
  <img src="https://aka.doubaocdn.com/s/WXRu2Ma8u6" width="100%" alt="三层半透明薄片叠在一条极细的基线上，最上一层边缘透出薄荷绿光">
</p>

<p align="center"><i>三层薄片叠在一条线上：每一层都是一次反解，最上面那层薄到只剩边缘的光——剩下的就是两个矩。外链为 30 天签名票据，到期需替换。</i></p>

想快速看懂这篇：先读上面那一段，再读下面这三条边界——它们圈出结论能用在哪。
