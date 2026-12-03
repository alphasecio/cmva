# cmva
Intentionally vulnerable app to demonstrate [CodeMender](https://cloud.google.com/security/codemender) capabilities, and integration with GitHub Actions via Workload Identity Federation.

## ⚙️ Setup

1. Fork this repository.
2. Enable the required APIs in your Google Cloud project:
    ```bash
     gcloud services enable \
       iam.googleapis.com \
       iamcredentials.googleapis.com \
       sts.googleapis.com \
       cloudresourcemanager.googleapis.com \
       serviceusage.googleapis.com \
       aiplatform.googleapis.com
    ```

3. Set up [Workload Identity Federation](https://github.com/google-github-actions/auth#workload-identity-federation-through-a-service-account) in your Google Cloud project, so the workflow authenticates without a service account key:
   - Create a Workload Identity Pool (e.g. `github-actions`).
   - Create an OIDC provider in the pool (e.g. `github-oidc`):
     - **Issuer URI:** `https://token.actions.githubusercontent.com`
     - **Audience:** default
     - **Attribute mappings:** `google.subject=assertion.sub`, `attribute.repository=assertion.repository`
     - **Attribute condition:** `assertion.repository_owner == 'GITHUB_USER'`
   - Create a service account (e.g. `cm-ci-sa`) with the **Agent Platform User** and **Service Usage Consumer** roles.
   - Bind the federated identity to the service account, and allow your fork to impersonate it:
      ```bash
     gcloud iam service-accounts add-iam-policy-binding SA_EMAIL \
       --role="roles/iam.workloadIdentityUser" \
       --member="principalSet://iam.googleapis.com/projects/PROJECT_NUMBER/locations/global/workloadIdentityPools/POOL_ID/attribute.repository/GITHUB_REPO"
      ```
      `GITHUB_REPO` is your fork's full name, e.g. `GITHUB_USER/cmva`.

4. Add three repository secrets (**Settings → Secrets and variables → Actions**):

| Secret             | Description                                   | Example                                                                                           |
|--------------------|-----------------------------------------------|---------------------------------------------------------------------------------------------------|
| `GCP_PROJECT`      | Project ID with CodeMender allowlisted        | `my-project-id`                                                                                   |
| `GCP_WIF_PROVIDER` | Full WIF provider resource name               | `projects/123456789/locations/global/workloadIdentityPools/github-actions/providers/github-oidc`  |
| `GCP_SA_EMAIL`     | Service account email                         | `cm-ci-sa@my-project-id.iam.gserviceaccount.com`                                                  |

5. Allow GitHub Actions to open PRs (**Settings → Actions → General → Allow GitHub Actions to create and approve pull requests**).                                                                                                                   
6. Run the `CodeMender CI/CD Guardrail` workflow (**Actions → CodeMender CI/CD Guardrail → Run workflow**).                                                                         
                                                                                                                                                                                       

## 🧠 Remarks
- Keep `main` untouched. Create a disposable `demo` branch for each live demo and run the workflow against it.
- Optionally, set the `finding_match` input to choose which finding to verify (default: `SQL Injection`).
- The first run finds vulnerabilities, verifies the selected one with a sandboxed exploit, fixes it, opens a PR, and fails the security gate. Merging the PR re-runs the workflow and clears the gate. If verification is inconclusive, re-run.
- Semgrep and CodeMender summaries appear side by side on the run's **Summary** page. Semgrep catches the pattern-based flaws; only CodeMender catches the semantic authorization flaws.
- CodeMender findings also appear under **Security → Code scanning** (filter by `branch:demo`), and each run attaches an interactive HTML report.
