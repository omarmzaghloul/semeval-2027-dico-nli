# SemEval 2027 Task 2 — DiCo-NLI, Track 1 (English)

A simple notebook-based research project for English phrase-pair natural language inference, focusing on semantic relations and directional consistency when phrase order is reversed.

Official task: [DiCo-NLI](https://inigolopezgazpio.net/SemEval-2027-Task-2-DiCo-NLI/).

Original dataset source: [Official training and development data](https://github.com/ilopezgazpio/SemEval-2027-Task-X-DiCo-NLI/tree/main/final_data).

## Notebooks

- [Data exploration](notebooks/01_eda.ipynb)
- [TF-IDF baseline](notebooks/02_baseline.ipynb)
- [Frozen DeBERTa](notebooks/03_frozen_deberta.ipynb)
- [Attention LoRA](notebooks/04_lora_attention.ipynb) adapts DeBERTa’s attention projections.
- [Attention and MLP LoRA](notebooks/05_lora_attention_mlp.ipynb) also adapts both existing feed-forward projections in each layer.

## Clone the repository

```bash
git clone https://github.com/omarmzaghloul/semeval-2027-dico-nli.git
cd semeval-2027-dico-nli
```
