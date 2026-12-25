# Power transforms: making skewed data look normal

**Box-Cox and Yeo-Johnson look for the exponent that makes a feature symmetric. This notebook tests both on four differently shaped samples, including one they cannot help.**

![Four samples before and after the Yeo-Johnson transform, with the normal curve: three become roughly normal, the sample with two groups keeps its two peaks.](images/power-transforms.png)

## What it shows

| Sample | Skewness before | Box-Cox | Yeo-Johnson |
|:--|--:|--:|--:|
| Log-normal | 8.28 | 0.00 | 0.12 |
| Exponential | 2.01 | -0.05 | 0.09 |
| With negative values | 0.92 | not usable | 0.02 |
| Two groups | 0.00 | -0.12 | -0.09 |

- **Both remove the skew.** For log-normal data Box-Cox finds λ = 0, which is exactly the logarithm: the right answer.
- **Yeo-Johnson accepts zeros and negative values**, Box-Cox needs strictly positive data.
- **Zero skewness is not normality.** The sample with two groups starts perfectly symmetric and stays two-peaked. No power transform can fix that; look at the histogram, not only at the number.

The code is in [PowerTransformers.ipynb](PowerTransformers.ipynb).

## Run it

```bash
pip install -r requirements.txt
jupyter lab
```

## Source

The starting point is Jason Brownlee's tutorial [How to Use Power Transforms for Machine Learning](https://machinelearningmastery.com/power-transforms-with-scikit-learn/).
