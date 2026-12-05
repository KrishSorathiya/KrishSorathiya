# Profile Repository & Contribution Snake Setup

## 1. Create and Push the GitHub Profile Repository

1. Create a **public** GitHub repository named **`KrishSorathiya`** under `https://github.com/KrishSorathiya` (recommended default branch: `main`).
2. Initialize Git locally and push all files in this directory (`README.md`, `assets/`, `docs/`, and `.github/workflows/snake.yml`):

```bash
git init -b main
git add .
git commit -m "Initialize GitHub profile README and contribution snake workflow"
git remote add origin https://github.com/KrishSorathiya/KrishSorathiya.git
git push -u origin main
```

## 2. Verify Repository Actions Permissions

In your `KrishSorathiya/KrishSorathiya` repository on GitHub:
1. Open **Settings → Actions → General**.
2. Under **Actions permissions**, ensure **Allow all actions and reusable workflows** (or appropriate policy) is enabled.
3. Under **Workflow permissions**, **Read and write permissions** is optional when `permissions: contents: write` is declared on the job (as configured in [`.github/workflows/snake.yml`](../.github/workflows/snake.yml)), unless an organization/repository policy restricts token escalation.

## 3. Run and Verify the Contribution Snake Workflow

The workflow triggers automatically on push to `main` or `master`, daily at `00:00 UTC` via `schedule`, and manually via `workflow_dispatch`:

1. Open the **Actions** tab in `KrishSorathiya/KrishSorathiya`.
2. Verify the **Generate Contribution Snake** run triggered on push (or click **Run workflow** manually).
3. Confirm both steps succeed:
   - `Generate contribution grid snake SVGs` (`Platane/snk/svg-only@v3`) generates `dist/github-contribution-grid-snake.svg` and `dist/github-contribution-grid-snake-dark.svg`.
   - `Publish SVGs to output branch` (`crazy-max/ghaction-github-pages@v4`) pushes both SVGs to the `output` branch.
4. Verify the live generated SVG URLs return HTTP `200 OK`:
   - `https://raw.githubusercontent.com/KrishSorathiya/KrishSorathiya/output/github-contribution-grid-snake.svg`
   - `https://raw.githubusercontent.com/KrishSorathiya/KrishSorathiya/output/github-contribution-grid-snake-dark.svg`

[`README.md`](../README.md) already points to both `output` branch URLs inside a `<picture>` block for automatic light/dark theme switching.
