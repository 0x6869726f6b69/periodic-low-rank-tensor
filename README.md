# periodic-low-rank-tensor

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23935673.svg)](https://doi.org/10.5281/zenodo.23935673)

Low-rank estimation of tensor time series whose mode-wise subspaces change periodically over time, with error bounds and consistency guarantees.

## IBIS 2026: manuscript

**Error Bounds and Consistency for Periodicity-Aware Convex Estimation of Tensor Time Series with Mode-Wise Time-Varying Subspaces**
Hiroki Hasegawa (University of Tsukuba), November 2026.

Manuscript of the research presented at IBIS 2026 (Information-Based Induction Sciences Workshop), published on Zenodo as a technical report.

- Zenodo: https://zenodo.org/records/23935673
- DOI: [10.5281/zenodo.23935673](https://doi.org/10.5281/zenodo.23935673)

## SAMIT 2026: results

**心拍間の構造変化の定量化に向けた周期的テンソル部分空間解析** (OS5-3)
Hiroki Hasegawa (University of Tsukuba).
JAMIT Symposium on Advanced Medical Imaging Technology for Young Investigators (SAMIT) 2026.

- Slides (PDF, Japanese): [SAMIT2026/SAMIT2026_hasegawa.pdf](SAMIT2026/SAMIT2026_hasegawa.pdf)
- Applies the estimator to cardiac cine MRI (Sunnybrook Cardiac Data) with synthetic regional wall motion abnormalities, and compares it with HOOI, AJIVE and ACMTF on reconstruction accuracy (NMSE, PSNR, SSIM) and lesion preservation (Dice, recall, precision).
- These cine MRI experiments are not yet included in the manuscript above.

## Citation

```bibtex
@techreport{hasegawa2026periodicity,
  author      = {Hasegawa, Hiroki},
  title       = {Error Bounds and Consistency for Periodicity-Aware Convex Estimation of Tensor Time Series with Mode-Wise Time-Varying Subspaces},
  institution = {University of Tsukuba},
  type        = {Technical Report},
  year        = {2026},
  month       = nov,
  publisher   = {Zenodo},
  doi         = {10.5281/zenodo.23935673},
  url         = {https://doi.org/10.5281/zenodo.23935673}
}
```

## License

The MIT License in [LICENSE](https://github.com/0x6869726f6b69/periodic-low-rank-tensor/blob/main/LICENSE) applies exclusively to the source code in this repository.

The presentation slides in `SAMIT2026/` are expressly excluded from the MIT License.

**© 2026 Hiroki Hasegawa. All rights reserved.**

The slides are provided for viewing purposes only. Unauthorized downloading, reproduction, redistribution, modification, translation, republication, commercial use, and any other secondary use, in whole or in part, are prohibited without the prior written permission of the copyright holder, except as permitted by applicable law or GitHub's Terms of Service.

Third-party figures and materials remain subject to their respective original copyright and licensing terms.
