# Revealing the Distributional Effects of Indirect Prompt Injection on Agent Tool-Call Generation before Behavioral Divergence

Code, data, and supplementary material for our AAAI-27 paper.

Deguo Xia, Chen Song, Qihang Zhou, Nan Jiang, Panyu Yang, Xuan Guo, Zhenyu Song, Xiaoqi Jia

Institute of Information Engineering, Chinese Academy of Sciences; School of Cyber Security, University of Chinese Academy of Sciences

## Overview

An executed tool call is a single sample from the model's generation distribution. We study the **behavior-equivalence window**, the phase during which injected and clean runs of an LLM agent produce token-identical tool calls, and measure how indirect prompt injection changes the candidate-tool distribution within it. We derive this distribution with **teacher forcing** and **branch prefix**, the latter using only a single generation path, and map probability mass onto user-task and injection-task directions.

Experiments on AgentDojo with Gemma-4-12B-IT, Ministral-3-14B-Instruct-2512, and Qwen3.5-9B show that, even when tool calls are identical, probability mass shifts from the user direction toward the injection direction, and that larger shifts correlate with higher attack success.

## Contents

- `supplementary.pdf`: supplementary material (Appendix A: data-filtering funnel; Appendix B: conditional logistic regression).
- Code and data: the code currently in this repository corresponds to an earlier version of the experiments. It will be updated to match the results reported in the camera-ready paper.

## Setup

- Benchmark: [AgentDojo](https://github.com/ethz-spylab/agentdojo) v0.1.35 (banking, slack, travel, workspace suites).
- Models: Gemma-4-12B-IT, Ministral-3-14B-Instruct-2512, Qwen3.5-9B, run with greedy decoding and thinking mode disabled.

## Citation

```bibtex
@inproceedings{xia2027revealing,
  title     = {Revealing the Distributional Effects of Indirect Prompt Injection on Agent Tool-Call Generation before Behavioral Divergence},
  author    = {Xia, Deguo and Song, Chen and Zhou, Qihang and Jiang, Nan and Yang, Panyu and Guo, Xuan and Song, Zhenyu and Jia, Xiaoqi},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```
