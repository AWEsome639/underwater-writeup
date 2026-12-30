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

如果只是想快速看懂这篇论文：先读上面那一段，再读上面这张表——三条边界圈出结论能用在哪。
