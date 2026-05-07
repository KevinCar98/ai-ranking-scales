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
  - For general research use the the CDA scale ()
  - For technical implementation plans use the FACTS scale (https://raw.githubusercontent.com/patrob/rpi-strategy/main/docs/scales/far-scale.md).
  - For coding use the FAR scale (https://raw.githubusercontent.com/patrob/rpi-strategy/main/docs/scales/far-scale.md).
```