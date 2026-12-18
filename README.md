---
title: Genomic Variant Clinical Classifier
emoji: 🧬
colorFrom: purple
colorTo: indigo
sdk: gradio
sdk_version: 5.9.1
app_file: app.py
pinned: false
license: mit
short_description: AI genomic variant ACMG classification system
python_version: "3.10"
---

# Genomic Variant Clinical Classifier

Classifies genomic variants with ACMG criteria using ClinVar and gnomAD data in an n8n agent.

**Status:** Working prototype | **Stack:** Python, Gradio, n8n | **Run:** `python app.py`

[What It Does](#what-it-does) · [Workflow Architecture](#workflow-architecture) · [Classification Tiers](#classification-tiers) · [Project Structure](#project-structure)

## What It Does

* **Variant intake**: Receives VCF data and case metadata by webhook
* **Evidence lookup**: Queries ClinVar for known classifications and gnomAD for population allele frequencies
* **ACMG review**: Uses GPT 4o mini to apply ACMG criteria codes per variant
* **Report routing**: Alerts a genetic counselor on pathogenic findings and sends the physician a full report

## Workflow Architecture

The n8n workflow parses variants from a submitted VCF file, gathers ClinVar and gnomAD evidence, and routes reports by pathogenicity. The Gradio app is the demo interface for the same classification flow.

```mermaid
flowchart TD
    A[Webhook Trigger] --> B[Extract Case Data]
    B --> C[Parse VCF Variants]
    C --> D[Query ClinVar]
    D --> E[Query gnomAD]
    E --> F[Apply ACMG Criteria]
    F --> G{Pathogenic Findings}
    G -->|YES| H[Alert Genetic Counselor]
    H --> I[Email Physician Report]
    G -->|NO| J[Email Routine Report]
```

## Classification Tiers

| Class | Basis | Action |
| --- | --- | --- |
| Pathogenic | Strong pathogenic criteria met | Genetic counseling and management |
| Likely pathogenic | Moderate pathogenic criteria met | Genetic counseling and family screening |
| Uncertain significance | Insufficient evidence | Document and review as evidence grows |
| Likely benign | Supporting benign criteria | No clinical action |
| Benign | Strong benign evidence | Document and close |

This app is for research and demonstration only. Output must not be used for clinical decision making without review by a board certified clinical molecular geneticist.

## Setup

* **Install**: Run `pip install -r requirements.txt`
* **Secret**: Add `OPENAI_API_KEY` in the Hugging Face Space settings for the live tab
* **Workflow**: Set physician and counselor email addresses and Gmail credentials in n8n
* **Run locally**: Run `python app.py`

## Project Structure

```text
genomic-classifier-agent/
  app.py
  requirements.txt
  README.md
```

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
