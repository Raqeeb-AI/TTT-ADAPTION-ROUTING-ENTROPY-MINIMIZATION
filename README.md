# TTT-ADAPTION-ROUTING-ENTROPY-MINIMIZATION

Improving Model Robustness on CIFAR-10-C using Test-Time Training (TTT)

## Team
- Md. Abdul Raqeeb (01FE23BCI019)
- Md. Sadiq Lakkundi (01FE23BCI057)
- Ayush Kabbur (01FE23BCI020)
- Krish Sharma (01FE23BCI033)

Guide: Prof. Priyadarshini Patil
Course: Deep Learning Minor Project
Department of Computer Science and Engineering (AI)
KLE Technological University

## Method
ResNet-18 adapted for CIFAR-10 with Test-Time Training using
Rotation Prediction and Entropy Minimization combined loss.

## Key Results
| Metric | Baseline | Our TTT |
|--------|----------|---------|
| Gaussian Noise Sev5 | 28.40% | 67.25% |
| Motion Blur Sev5 | 63.15% | 83.00% |
| Mean Corruption Error | 26.32% | 16.75% |
| mCE Relative Improvement | — | 36.4% |

## How to Reproduce
1. Install dependencies: pip install -r requirements.txt
2. Download CIFAR-10-C from https://zenodo.org/record/2535967
3. Upload to Google Drive at MyDrive/DL_Project/
4. Run notebooks in order: Phase1_2 then Phase3 then Phase4
5. All outputs save automatically to Google Drive

## Reference
Sun et al. 2020 — Test-Time Training with Self-Supervision
for Generalization under Distribution Shifts
github.com/yueatsprograms/ttt_cifar_release
