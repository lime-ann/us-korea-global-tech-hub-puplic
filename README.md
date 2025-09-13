# us-korea-global-tech-hub-puplic
```yaml
name: Generate PDF from plan_public.md

on:
  push:
    branches:
      - main

jobs:
  md_to_pdf:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Install pandoc
        run: sudo apt-get update && sudo apt-get install -y pandoc

      - name: Convert Markdown to PDF
        run: pandoc public_plan/plan_public.md -s -o public_plan/plan_public.pdf

      - name: Show PDF file
        run: ls -l public_plan/plan_public.pdf

      - name: Commit and push PDF back to main
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions@github.com"
          git add public_plan/plan_public.pdf
          if git diff --cached --quiet; then
            echo "No changes to commit."
          else
            git commit -m "Auto: update plan_public.pdf from plan_public.md"
            git push origin main
          fi
```
