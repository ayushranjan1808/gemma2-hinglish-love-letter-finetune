# Gemma-2-9B Hinglish & Hindi Love Letter Generator

Fine-tuned **Google Gemma 2 (9B)** using **Unsloth** (QLoRA, 4-bit) to generate emotionally grounded love letters with couplets/shayari across 10 relationship scenarios.

- **Model Weights (Hugging Face):** [Ayush1029384756/gemma2-9b-hinglish-love-letters](https://huggingface.co/Ayush1029384756/gemma2-9b-hinglish-love-letters)
- **Base Model:** `unsloth/gemma-2-9b-it-bnb-4bit`
- **Dataset:** 405 curated examples across Hinglish, Pure Hindi (Devanagari), and English-Urdu mix
- **Training Hardware & Config:** NVIDIA Tesla T4 GPU, 150 steps, LoRA rank `r=16`, learning rate `2e-4` (training loss reduced from `2.02` to `0.49`)

## Situations Covered
1. First Proposal / Crush Confession
2. Long-Distance Missing You
3. Apology / Making Up
4. Anniversary / Relationship Milestone
5. Partner's Birthday
6. Late-Night Deep Thoughts
7. Emotional Support & Appreciation
8. After First Date
9. Playful & Flirty
10. Future Dreams & Forever Promises

## Quick Start

```bash
pip install unsloth torch transformers
python inference.py
