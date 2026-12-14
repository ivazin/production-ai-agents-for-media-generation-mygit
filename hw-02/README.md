# Homework 2: Media Agent

This directory contains the files for Homework 2 in the **Multi-Agent Media Workflows** module (lessons 2.1–2.4).

## What's inside

- `03-gpu-tools.ipynb` — the notebook from lesson 2.3, adapted for **Q1–Q3**. It uses the story idea about Leo's red bicycle, includes six prompts in `job_instructions`, and reports `seconds` and `cost_per_image`.
- `04-judge-loop.ipynb` — the notebook from lesson 2.4 with a new **Homework 2 (Q4–Q6 & Own Idea)** section at the end. You can work through the exercises without repeatedly editing the brief and rerunning the entire notebook.
- `gen.py`, `agent_utils.py`, `gpu_utils.py`, `job_gen.py` — helper modules from the course.
- `judge-fixtures/` — test images and prerecorded video for lesson 2.4. No GPUs required.
- `.env` / `.env.example` — secrets and configuration. Git ignores `.env` because it's listed in `.gitignore`.

## Quick start

1. **Set the required variables in `hw-02/.env`** to get started:
   - `NEBIUS_API_KEY` — your Nebius Token Factory API key. Both `03` and `04` require it.
   - `BUCKET` — your Nebius Object Storage bucket name without the `s3://` prefix. Only `03` needs it for the Serverless Job.
   - If your bucket is outside `eu-north1`, uncomment and update `S3_ENDPOINT_URL`.

2. **Check both CLIs before running `03-gpu-tools.ipynb`**. You can skip this step for `04-judge-loop.ipynb`.
   - Sign in to the `nebius` CLI with the correct profile. `nebius-serverless` uses that profile.
   - Make sure the `aws` CLI can access your bucket. The notebook downloads the images and `metrics.json` from it once the job finishes.

3. **Start Jupyter**. The dependencies have already been added to the repository's root `pyproject.toml` using `uv`.
   ```bash
   uv run jupyter lab
   ```
   Both notebooks locate `hw-02` automatically, even if you start Jupyter from the repository root.

## Tips for saving time and avoiding unexpected charges

- **Endpoints and jobs work differently.** An endpoint started with `start_endpoint` incurs charges the entire time it's `RUNNING`, even when the agent sends no requests. In section 1, the `try ... finally: stop_endpoints()` block stops the endpoint after the run. If the Jupyter kernel crashes, the endpoint will keep running.
- **Always check for active resources after running `03-gpu-tools.ipynb`:**
  - Run the **Clean up** cell at the end of the notebook.
  - Double-check in your terminal:
    ```bash
    nebius ai endpoint list
    nebius ai job list
    ```
    No endpoints should be `RUNNING`, and all jobs should have finished.
- **`04-judge-loop.ipynb` incurs no GPU charges.** The notebook replays images and video from `judge-fixtures/` instead of generating them. Only the agent and `image_judge` make live API calls to the LLM through Token Factory.
- **Why `Q2` rejects six prompts:** `generate_keyframe_options` has a hardcoded limit of `MAX_OPTIONS = 4`. On the first attempt with six prompts, the tool raises `ModelRetry` before the job starts. The agent then retries with a prompt count within the limit.
- **Your own idea (Learning in Public):** At the end of `04-judge-loop.ipynb`, you'll find a `berlin_brief` template for images from `hw-01/runs/`. Use it to run the judge on your frames from Homework 1 and see what it catches or misses.
