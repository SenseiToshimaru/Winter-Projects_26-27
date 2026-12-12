# Week 1 – Part D prediction

**Prediction:** if the probe noise doubles, the spread (standard deviation) of my
estimate of sigma1 would **double** (grow by a factor of 2).

**Reasoning:** the fit is linear least squares, theta_hat = (A^T A)^-1 A^T v, so the
error in theta_hat is a fixed linear map of the noise: std(rho1_hat) is proportional to
the noise std, and A (my probe positions) does not change. Since sigma1 = 1/rho1 and the
error is small compared with rho1, sigma1 is approximately linear in rho1 locally, so
std(sigma1_hat) is also proportional to the noise: 2x noise -> about 2x spread.
