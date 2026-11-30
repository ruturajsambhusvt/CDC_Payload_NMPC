# Centralized NMPC for Cooperative Payload Transportation

Source of the project page for

> **Safety-Critical Centralized Nonlinear MPC for Cooperative Payload Transportation by Two Quadrupedal Robots**
> Ruturaj S. Sambhus, Yicheng Zeng, Kapi Ketan Mehta, Jeeseop Kim, Kaveh Akbari Hamed
> *IEEE Conference on Decision and Control (CDC)*, 2026

[Project page](https://ruturajsambhusvt.github.io/CDC_Payload_NMPC/) ·
[arXiv](https://arxiv.org/abs/2604.03200) ·
[Video](https://youtu.be/tsVo09eszCo)

Two Unitree Go2 robots and their shared payload are modeled as three rigid bodies coupled by holonomic constraints. One nonlinear MPC plans all three at 60 Hz, keeps the interaction wrenches as decision variables and enforces obstacle avoidance for the robots and the payload with higher-order control barrier functions.

This repository holds the website, in `docs/`, served by GitHub Pages.

## Citation

```bibtex
@inproceedings{sambhus2026centralized,
  author    = {Sambhus, Ruturaj S. and Zeng, Yicheng and Mehta, Kapi Ketan and
               Kim, Jeeseop and Akbari Hamed, Kaveh},
  title     = {Safety-Critical Centralized Nonlinear {MPC} for Cooperative
               Payload Transportation by Two Quadrupedal Robots},
  booktitle = {IEEE Conference on Decision and Control (CDC)},
  year      = {2026},
  note      = {arXiv:2604.03200}
}
```

## Acknowledgment

The work of R. S. Sambhus and K. Akbari Hamed is partially supported by the National Science Foundation under Grant 2423725.
