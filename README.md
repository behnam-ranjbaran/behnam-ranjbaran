# Behnam Ranjbaran

**Computer vision · Efficient inference · Edge AI**

I work on making object detectors run faster on GPUs and edge devices. I completed an MSc in Digital Electronics at Amirkabir University of Technology, where I researched efficient attention for transformer-based object detection.

## Research

- **Project-Last** speeds up deformable attention by moving a costly operation until after sampled features have been combined. [Lab repository](https://github.com/sweetslab/PL-MSDeformableAttn) · [Preprint](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7597394)
- **SparseVP** skips computations for features the detector never samples and reuses the result when queries sample the same location. Evaluated on RT-DETR and Deformable DETR. [Lab repository](https://github.com/sweetslab/SparseVP-MSDA)

## Public projects

| Project | What to explore |
| --- | --- |
| [QLIF in MATLAB](https://github.com/behnam-ranjbaran/QLIF-matlab) | A MATLAB neuron model with MNIST training and evaluation. [Saved test confusion matrix](https://github.com/behnam-ranjbaran/QLIF-matlab/blob/master/src/Result/confusion_matrix_test.png) |
| [Pill Reminder](https://github.com/behnam-ranjbaran/Pill-Reminder) | A Python and AWS Lambda prototype for scheduled Telegram reminders. [Architecture diagram](https://github.com/behnam-ranjbaran/Pill-Reminder/blob/master/architecture.pdf) |

My applied work also includes custom CPU kernels for low-precision RT-DETR and integer-only YOLOv8 inference on FPGA.

[LinkedIn](https://www.linkedin.com/in/behnam-ranjbaran-84077557/)
