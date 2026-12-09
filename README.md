<p align="center">
  <img src="assets/banner.png" alt="Gemma 4 Developer Agent Competition: bronze medal" width="100%">
</p>

# Gemma 4 Developer Agent Competition:

Bronze medal in Google DeepMind's Gemma 4 Developer Agent Competition on Kaggle (2026). Final placement in the top ~600 of ~7000 teams.

## Challenge:

Build an autonomous software engineering agent on open-weight Gemma 4 models. The agent receives a real Python repository and a GitHub-style issue. It works inside a sandboxed container, edits the code and submits a patch. Hidden tests decide whether the issue is fixed.
Scoring runs offline on Kaggle hardware (4× NVIDIA L4 GPUs) with no internet access. Every run must fit fixed limits on time and tool calls.

## Result:

| | |
|---|---|
| Medal | Bronze |
| Final rank | Top ~600 of ~7,000 teams [ADD: exact rank, e.g. #574 of 7142] |
| Boards entered | Main board (Gemma 4 31B) and the small-model bonus board (Gemma 4 E4B) |
| Period | September to December 2026 |
| Team | Alpha 3 with 3 teammates  |

<!-- <p align="center"><img src="assets/medal.jpg" alt="Kaggle Bronze Medalist" width="60%"></p> -->

## What & How we worked on this competition:

- Designing and configuring an agent with Google's Agent Development Kit (ADK) for an offline, budget-limited setting
- Serving open-weight models with vLLM on multi-GPU hardware
- Building a local evaluation harness so each change was measured before submission
- Tracking many agent versions against a fixed set of development tasks
- Fine-tuning experiments with LoRA and QLoRA on Colab A100 GPUs
- Reading agent traces to find where and why runs failed

## Tools:

Python · Gemma 4 (31B and E4B) · Google ADK · vLLM · LiteLLM · PEFT (LoRA, QLoRA) · Docker · pytest · Kaggle notebooks · Google Colab

## About this repository:

This page is a summary of the work and its result. The agent, its prompts and configurations, the notebooks and the experiment data are private. I'm happy to walk through the work in an interview or a call.

This repository holds no competition data, model weights or code.

## Links:

- Competition: https://www.kaggle.com/competitions/gemma-4-developer-agent
- My Kaggle profile: https://www.kaggle.com/khmoezurrehman
- LinkedIn: https://www.linkedin.com/in/moez-ur-rehman/

## Thanks:

Thanks to Google DeepMind and Kaggle for running the competition. Thanks to Simon & and BrainCloud for contributing to this competition as a team(Alpha 3).
