# Dataset Card: Aagron Autonomous Brain Synthetic Dataset v1.0.0

## Overview
- **Organization**: Aagron Forum
- **Product**: Aagron Campus / Aagron Autonomous Brain
- **Activities Covered**: 880 / 880 (Source: `Aagron_880_Activity_Datasets_White.pdf`, 88 pages)
- **Total Unique Accepted Records**: 602,500
  - Training: 442,000
  - Validation: 55,250
  - Testing: 55,250
  - Challenge: 50,000
- **Generation Method**: `programmatic_template` (deterministic rule-grounded synthetic generation; no paid LLM APIs used)
- **Intended Use**: Supervised fine-tuning, instruction tuning, tool calling, permission-aware orchestration, and evaluation of a capable existing base LLM. **Not** sufficient alone to pretrain a foundation model from scratch.

## Known Limitations
1. **Simulated ERP Contracts**: All 20 registered tools use clearly labelled `SIMULATED_INTERFACE` schemas and must be mapped to verified Aagron Campus production APIs prior to live deployment.
2. **Synthetic Institutional Policies**: Business rules are labelled `SYNTHETIC_ASSUMPTION` or `REQUIRES_DOMAIN_REVIEW` (statutory/tax/board/child-protection activities). They do not constitute legal advice or verified statutory compliance.
3. **Multimodal Dependencies**: 62 activities involve speech, images, cameras, sensors, or hardware readers; text-only records train orchestration and decision logic, not ASR/TTS/CV/hardware drivers.
4. **Human Review Pending**: Automated 16-check validation passed (`AUTOMATED_PASS`), and a stratified sample of 4,400 records has been exported for domain expert review (`HUMAN_APPROVED` is never auto-assigned).
