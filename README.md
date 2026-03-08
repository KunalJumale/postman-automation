# Postman API Automation

## What This Repo Does

This repository contains **Postman collections** and **environments** used to run automated API tests via the **Postman CLI** in a CI/CD pipeline powered by **GitHub Actions**.

Every time code is pushed or a pull request is opened, GitHub Actions automatically triggers the workflow, authenticates with Postman, and runs the API test collections. Test results are exported to the `reports/` folder for review.

---

## Prerequisites

Before you can run tests locally or set up CI, make sure you have the following:

| Requirement | Details |
|---|---|
| **Postman Account** | Sign up at [postman.com](https://www.postman.com) |
| **Postman API Key** | Generate one from your [Postman Account Settings](https://go.postman.co/settings/me/api-keys). It looks like `PMAK-xxxxx` |
| **Postman CLI** | Install via npm: `npm install -g @postman/cli` or via curl (see below) |
| **Node.js** | Required if installing Postman CLI via npm. Download from [nodejs.org](https://nodejs.org) |
| **Git** | Required to clone and manage this repository |

### Installing Postman CLI

**Via npm:**
```bash
npm install -g @postman/cli
```

**Via curl (macOS/Linux):**
```bash
curl -o- "https://dl-cli.pstmn.io/install/osx_arm64.sh" | sh
```

---

## Folder Structure

```
postman-automation/
├── postman/
│   ├── collections/        # Exported Postman collection JSON files
│   └── envs/               # Exported Postman environment JSON files
├── reports/                # Test run reports (JSON / JUnit / HTML)
├── .github/
│   └── workflows/          # GitHub Actions CI workflow YAML files
└── README.md
```

### Folder Details

| Folder | Purpose |
|---|---|
| `postman/collections/` | Store your exported Postman collection `.json` files here. Each file represents a set of API requests and tests. |
| `postman/envs/` | Store your exported Postman environment `.json` files here. Environments hold variables like `base_url`, tokens, etc. |
| `reports/` | Test run output files (JSON, JUnit XML, HTML) are saved here after each run — locally or in CI. |
| `.github/workflows/` | Contains GitHub Actions workflow `.yml` files that define the automated CI pipeline. |

---

## How to Run Locally

Follow these steps to run your Postman collection from the command line on your local machine.

### Step 1 — Log in to Postman CLI

```bash
postman login --with-api-key YOUR_POSTMAN_API_KEY
```

> Replace `YOUR_POSTMAN_API_KEY` with your actual API key (e.g., `PMAK-xxxxx`).

### Step 2 — Run a Collection

```bash
postman collection run postman/collections/YOUR_COLLECTION.json \
  -e postman/envs/YOUR_ENVIRONMENT.json \
  --reporters cli,json \
  --reporter-json-export reports/results.json
```

> Replace `YOUR_COLLECTION.json` and `YOUR_ENVIRONMENT.json` with your actual filenames.

**What each flag does:**

| Flag | Description |
|---|---|
| `-e` | Specifies the environment file to use |
| `--reporters cli,json` | Outputs results to the terminal AND saves a JSON report |
| `--reporter-json-export` | Path where the JSON report file will be saved |

---

## How CI Runs (GitHub Actions)

The pipeline is defined in `.github/workflows/api-tests.yml`.

### Triggers
| Event | Branches |
|-------|----------|
| `push` | all branches |
| `pull_request` | all branches |

### Pipeline Steps
```
1. Checkout repository
2. Set up Node.js 18
3. Install Postman CLI  →  npm install -g @postman/cli
4. Login                →  postman login --with-api-key $POSTMAN_API_KEY
5. Create reports/      →  mkdir -p reports
6. Run each collection  →  postman collection run ... --reporters cli,json
7. Upload reports       →  GitHub Actions artifact (retained 30 days)
8. Fail if any failed   →  exit 1 if any collection step outcome != success
```

### Adding the `POSTMAN_API_KEY` Secret

1. Go to your GitHub repository
2. Click **Settings** → **Secrets and variables** → **Actions**
3. Click **New repository secret**
4. Set **Name** to `POSTMAN_API_KEY`
5. Set **Value** to your Postman API key
   - Get it from: Postman → Profile icon → **Settings** → **API keys** → **Generate API Key**
6. Click **Add secret**

> ⚠️ Never commit your API key directly in the YAML file. Always use `${{ secrets.POSTMAN_API_KEY }}`.

### Viewing Results
- Live logs: **Actions** tab → select a run → expand any step
- Downloaded reports: **Actions** tab → select a run → scroll to **Artifacts** → download `postman-test-reports`
- Reports contain both `.log` (human-readable) and `-results.json` (machine-readable) files

---

## Tips for Beginners

- **Export your collection** from Postman: Open the collection → click `...` → **Export** → save the `.json` file to `postman/collections/`
- **Export your environment** from Postman: Go to **Environments** → click `...` next to your environment → **Export** → save to `postman/envs/`
- **Never commit your API key** directly in code — always use GitHub Secrets or environment variables
- **Check the `reports/` folder** after a run to review detailed test results

---

## Resources

- [Postman CLI Documentation](https://learning.postman.com/docs/postman-cli/postman-cli-overview/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Postman Learning Center](https://learning.postman.com/)
