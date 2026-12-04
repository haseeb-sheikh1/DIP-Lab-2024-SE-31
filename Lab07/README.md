# Digital Image Processing Lab: Lab Task 07, Frequency Domain Filtering

| | |
| --- | --- |
| **Name** | Sheikh Haseeb-ur-Rehman |
| **Roll No** | 2024-SE-31 |
| **Semester** | Fifth (Session 2024-28, SE) |
| **Department** | Software Engineering, University of Azad Jammu and Kashmir |
| **Lab Instructor** | Engr. Fahad Nisar |

## Objective

Apply the Lab 7 ideas (filter shape, cutoff, order, ringing, high-pass, the convolution theorem and periodic-noise removal) to filters that were not covered in the lecture:

- trapezoidal, exponential and raised-cosine low-pass filters
- the 5×5 box (mean) filter
- the high-boost filter (Lab Task 1)
- the Butterworth notch-reject filter (Lab Task 2)

## Files

| File | Description |
| --- | --- |
| `2024-SE-31-LAB07.ipynb` | The complete lab: code, figures, results, dry-run exercises, viva answers and rule checklist. |
| `README.md` | This file. |

## Requirements

- Python 3
- Jupyter Notebook (or JupyterLab)
- NumPy
- Matplotlib
- scikit-image

```bash
pip install numpy matplotlib scikit-image notebook
```

No image files need to be downloaded. The two test images (`camera` and `moon`, both 512×512 grayscale) come from `skimage.data`.

## How to run

```bash
jupyter notebook 2024-SE-31-LAB07.ipynb
```

Then choose **Kernel → Restart & Run All**. Run the cells in order, because later cells reuse variables from earlier ones (`D`, `lowpass`, `step`, and so on). The notebook is saved with all outputs already included.

## Notebook contents

| Section | Topic |
| --- | --- |
| 1 | Setup: load both images as grayscale `float64` |
| 2 | Helpers: `distance_grid` and `apply_filter` (reused from Lab 7), plus `check_H`, `psnr`, `mean_gradient`, `excursion` and `show` |
| 3 | The three new low-pass filters (D0 = 30) |
| 4 | Ringing, read from min/max values and a synthetic step edge |
| 5 | Exponential low-pass, order n = 1, 2, 4, 8 |
| 6 | Matching high-pass filters, and low-pass + high-pass = original |
| 7 | Raised-cosine low-pass at four cutoffs (fraction of H > 0.5) |
| 8 | Box filter and the convolution theorem |
| 9 | Lab Task 1: high-boost filter |
| 10 | Lab Task 2: notch-reject filter against a band-reject ring |
| 11 | Dry-run exercises (typed calculations, checked against the code) |
| 12 | Viva preparation |
| 13 | Rule checklist (R1 to R6) |

## Key results

- **Ringing.** The trapezoidal filter rings most. On the camera its result runs from −9.73 to 272.87, while the raised cosine and the n = 2 exponential stay inside 0–255. On a 50 → 200 step edge the exponential (n = 2) gives exactly 50.00 to 200.00.
- **Exponential order.** The camera's total overshoot is 0.00, 0.00, 4.60 and 24.89 grey levels for n = 1, 2, 4, 8.
- **Low-pass + high-pass.** The sum reproduces the original to rounding error (largest difference below 2e-13).
- **Raised cosine.** The fraction of the spectrum with H > 0.5 matches the disc-area prediction π·D0² / (M·N), for example 0.07656 against 0.07670 at D0 = 80.
- **Box filter.** The spatial 5×5 mean and the frequency-domain blur agree to rounding error. H has a minimum of −0.2500, and 47.9 % of the spectrum is negative, so fine detail comes out contrast-reversed (4-pixel stripes return with a correlation of −1.0000).
- **High-boost.** The mean brightness is unchanged for every k. The camera's mean gradient rises from 7.341 to 36.455 at k = 4.
- **Notch-reject.** Noise is 25·sin(2π(u0·x/M + v0·y/N)) with (u0, v0) = (36, 48). Both peaks are found automatically at (+36, +48) and (−36, −48). PSNR against the clean image:

| Image | PSNR |
| --- | --- |
| Noisy | 23.18 dB |
| Band-reject ring | 34.56 dB |
| Butterworth notch-reject | 46.93 dB |

  Notch-pass recovers the added noise pattern with a correlation of 0.9979.

## Lab rules followed

| Rule | Summary |
| --- | --- |
| R1 | Every image is cast to `float64` before any FFT. |
| R2 | Every filter is built on the `fftshift`-centred spectrum. |
| R3 | Every filter is real and image-shaped, and its min and max are printed through `check_H`. |
| R4 | High-pass = 1 − low-pass, and notch-pass = 1 − notch-reject. |
| R5 | Only the real part of the inverse FFT is kept, and clipping to 0–255 happens only for display. |
| R6 | Every result is judged against the clean original, not the noisy image. |

"Equal to rounding" is tested as *largest difference < 1e-9*, and the actual difference is printed next to each check.

## Author

Sheikh Haseeb-ur-Rehman, 2024-SE-31
