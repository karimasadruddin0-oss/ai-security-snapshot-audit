# GitHub setup checklist

1. Create a **Public** repository named `ai-security-snapshot-audit`.
2. Upload the contents of this folder to the repository root (including the hidden `.github` folder).
3. Commit to the `main` branch.
4. Open the repository's **Actions** tab and confirm **Repository Validation** completes successfully.
5. If the workflow does not run, confirm the workflow file path is exactly `.github/workflows/lint.yml`.
6. Submit the public repository URL and the PowerPoint file through Canvas.

The workflow checks that `ai_bom.json` is valid JSON and that required README sections are present.

**Important:** A green workflow check validates repository structure/content checks only. It does not prove the AI system is secure or that recommended controls are deployed.
