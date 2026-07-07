# Winnowly

**AI resume screening for Windows.** Paste a job description, drop in a folder of resumes,
and get a ranked shortlist in minutes — with per-skill matching, subscores, and a hiring
pipeline. Runs **fully local by default**, so candidate data never leaves your machine.

**Website: [winnowly.com](https://winnowly.com/)**

## Download

**[⬇ Download for Windows (x64)](https://github.com/tiago-gomes/winnowly/releases/latest/download/Winnowly-Setup.exe)**

Or browse all versions on the [Releases page](https://github.com/tiago-gomes/winnowly/releases).
The app updates itself automatically once installed.

## What it does

- **Screen & rank candidates** — add resumes (PDF / DOCX / TXT) and get an AI-scored,
  ranked shortlist against your job description.
- **Auto-detects your local AI** — finds the local model runtimes installed on your machine
  (Ollama, LM Studio, vLLM) and checks your GPU has enough memory to run them.
- **Per-skill match matrix** — every key skill from the JD graded **Meet / Partial / Missing**
  for each candidate.
- **Detailed scoring** — overall score plus skills / experience / education subscores,
  strengths, gaps, a summary, and a hire recommendation.
- **AI-generation check** — an estimate of how likely each resume was written by a
  generative model, with flagged sections.
- **Hiring pipeline** — a Kanban board to move candidates through
  Application received → Shortlisted → Interview → Rejected.
- **Bulk email** — email everyone in a pipeline stage from your default mail client, with
  editable, role-aware templates.
- **History, HR reports & CSV export** — every screening saved, with a shareable printable
  report and full CSV (including a column per skill).

## Privacy first

By default Winnowly runs against a **local model** (LM Studio / vLLM / Ollama) — resumes,
scores, and candidate details stay on your computer. All parsing and AI calls happen locally.
A **Claude (Anthropic API)** provider is optional if you prefer cloud-quality scoring.

## Requirements

- Windows 10 / 11 (64-bit)
- A dedicated GPU with ~8 GB of VRAM for local models, **or** an Anthropic API key for Claude

## Pricing

One-time **€99 lifetime license** — no subscription. A free trial screens up to 20 resumes
per run so you can evaluate it first. Buy a license at **[winnowly.com](https://winnowly.com/)**.

## Support

Questions or issues? Open an [issue](https://github.com/tiago-gomes/winnowly/issues)
or visit **[winnowly.com](https://winnowly.com/)**.
