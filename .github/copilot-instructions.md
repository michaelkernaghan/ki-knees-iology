This repository contains static kinesiology and physiotherapy assets and a small Naive Bayes model artifact. There is no application code.

Purpose
- Summarize: the repo holds PDFs, images and a model file `nb_model_build_attachment_beauty_and_fitness.json` used for simple text classification (positive class `beauty_and_fitness`).
- Primary authoring activity: add or update content files (PDFs, images) and occasionally update the JSON model artifact.

Big picture for an AI coding agent
- There are no services, build systems, or tests to run in this repo — it is a content+artifact repository.
- Key files:
  - `nb_model_build_attachment_beauty_and_fitness.json` — a trained Naive Bayes model (keys: `classes`, `model_type`, `positive_class_label`, `vocab_idfs`). Example: add new vocab entries as `"word": [id, idf]`.
  - PDFs (e.g. `Kinesiology_Exercise_Plan.pdf`, `Physio_Weekly_Tracker.pdf`) — user-facing assets; prefer leaving originals untouched and add derived text (`.md`) if transformation is needed.

When asked to make changes
- If the user asks to add or update content, prefer creating a new file rather than editing PDFs in-place. Example pattern: add `docs/<name>.md` summarising a PDF and include a link to the original PDF in the repo root.
- If updating the JSON model artifact, preserve its structure. Minimal example to add a vocab entry:

  "vocab_idfs": {
    "newword": [600, 3.2]
  }

- When making model changes, explain where the data came from and why the numeric fields were chosen; do not invent plausible model parameters without user confirmation.

Repo-specific conventions
- Filenames use underscores and often include dates for receipts (e.g. `healthOnePhysiotherapy-Receipt-2025-04-03.pdf`). Keep the existing naming style when adding files.
- Keep originals (PDFs) at repository root and put derived text or machine-readable artifacts under `docs/` or `data/` respectively.

Developer workflows & commands
- There is no build/test system. Use simple Git workflows on Windows PowerShell:

  ```pwsh
  git status
  git add .github/copilot-instructions.md
  git commit -m "Add Copilot instructions"
  git push
  ```

- If converting PDFs to text, use an external OCR or `pdftotext` locally, then commit the resulting `.md` or `.txt` to `docs/`.

Integration and external dependencies
- This repo has no runtime integrations. Any processing (OCR, model retraining) requires external tools: Python, scikit-learn, or custom scripts — these are not present here.

What not to do
- Do not attempt to run or re-train the model from the JSON alone — the repo lacks the training pipeline and source data. Ask the user before making numeric changes to `classes` or `feature_log_probs`.
- Avoid modifying PDFs in-place; instead, create derived artifacts and document the transformation steps.

If you need more
- Ask the user for the intended goal (e.g., "index PDFs", "convert to website", "retrain model"). Provide a short plan and list of required external tools before making large edits.

Examples (quick prompts agents can use)
- "Create `docs/` summaries for each PDF in repo root and commit them."
- "Add an entry to `vocab_idfs` in `nb_model_build_attachment_beauty_and_fitness.json` for the token 'rehab' with id 601 and idf 3.0 — confirm before committing." 

End of file.
