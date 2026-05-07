# AI ranking scales
A collection of ranking scale systems to include on AI research prompts.

## Overview
The goal of this repo is to provide AI response ranking scales to include in your prompts. It makes AI rank his own answers and consequently improve it if the minimum thresholds are not met.

Each ranking scale is used for different purposes:
- CDA - General research quality
- FACTS - Technical implementation plan quality (source: https://github.com/patrob/rpi-strategy)
- FAR - Software research quality (source: https://github.com/patrob/rpi-strategy)

## Examples
Ai chats: Prompt context additional instructions:
```
Always review your answers before responding. Provide a confidence score using the most adequate scale system:
  - Feneral research use the the CDA scale (https://raw.githubusercontent.com/KevinCar98/ai-ranking-scales/refs/heads/main/scales/cda-scale.md)
  - Technical implementation plans use the FACTS scale (https://raw.githubusercontent.com/KevinCar98/ai-ranking-scales/refs/heads/main/scales/far-scale.md).
  - Coding use the FAR scale (https://raw.githubusercontent.com/KevinCar98/ai-ranking-scales/refs/heads/main/scales/far-scale.md).
```