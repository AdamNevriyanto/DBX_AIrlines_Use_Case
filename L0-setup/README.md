# Level 0: Foundations and setup

**Status:** Completed on December 30, 2026. Steps 1 to 11 were executed and confirmed by the owner; step 12 is the pull request that records them.

## TL;DR

- **What you build:** the base every later level stands on. A GitHub repository with branch rules, an S3 layout for airline data, a read/write storage credential, a dedicated Unity Catalog catalog `airlines` with medallion schemas, a service principal for jobs, and the Databricks CLI on your PC.
- **What you learn:** why a project gets its own catalog with its own managed storage, the difference between a landing zone and managed storage, read/write vs read-only credentials, catalog and schema design for a medallion architecture, and CLI authentication with OAuth.
- **Cost and time:** about 1 to 2 hours. Cost is close to zero: empty S3 prefixes and a few seconds of Serverless SQL.

**What you reuse.** You already did the basics in [DE-Technical-Use-Case scenario 01](https://github.com/AdamNevriyanto/DE-Technical-Use-Case/blob/main/databricks/01-read-from-s3/README.md): workspace `dbx-workspace` in `us-east-1`, metastore `metastore_aws_us_east_1`, and bucket `de-use-cases`. This level reuses them and does not repeat their explanations. What is new here: **write** access, a **managed storage location** for a catalog, and the **CLI**.

## Flow diagram

```mermaid
flowchart LR
  subgraph GH["GitHub"]
    REPO["DBX_Airlines_Use_Case (public)"]
    RULE["Ruleset protect-main"]
  end
  subgraph AWS
    LAND["s3://de-use-cases/dbx-airlines/landing/"]
    MAN["s3://de-use-cases/dbx-airlines/managed/"]
    ROLE["IAM role dbx-airlines-uc-role (read/write)"]
  end
  subgraph DBX["Databricks / Unity Catalog"]
    CRED["Storage credential airlines_s3_credential"]
    LLOC["External location airlines_landing_location"]
    MLOC["External location airlines_managed_location"]
    CAT["Catalog airlines"]
    SCH["Schemas raw, bronze, silver, gold"]
    VOL["Volume airlines.raw.landing"]
    SP["Service principal airlines-jobs-sp"]
  end
  PC["Your PC: Git + Databricks CLI"]
  RULE --> REPO
  PC -->|"push"| REPO
  PC -->|"OAuth"| DBX
  CRED -->|"assumes"| ROLE
  ROLE --> LAND
  ROLE --> MAN
  LLOC --> CRED
  MLOC --> CRED
  CAT -->|"managed location"| MLOC
  CAT --> SCH
  VOL -->|"governed by"| LLOC
  SP -.->|"grants"| SCH
```

## Prerequisites

- Workspace `dbx-workspace` (AWS, `us-east-1`) assigned to a Unity Catalog metastore. Confirmed in DE-Technical-Use-Case scenario 01.
- Bucket `de-use-cases` in `us-east-1`.
- Git and Git Bash installed on your PC, and a GitHub account.
- Databricks account admin, for the service principal.

## Key concepts

| Concept | Simple explanation | Analogy |
| --- | --- | --- |
| Landing zone | Where raw files arrive, exactly as the source sent them. Nothing edits them. | The airport arrivals hall |
| Managed storage | Where Unity Catalog stores the files of **managed** tables. Unity Catalog decides the folder names; you never touch these files directly. | The airline's back office: staff only |
| Managed table | A table whose data files and lifecycle Unity Catalog fully owns. `DROP TABLE` removes the data too (after a retention period). Gets automatic optimization features. Recommended default. | A hotel room: the hotel cleans and maintains it |
| External table | A table over files at a path you control. `DROP TABLE` only removes the metadata. | Your own apartment: you maintain it |
| Catalog-level managed location | A catalog can have its own storage path for its managed tables, instead of the metastore's default. Keeps one project's data in one place, with its own cost and access boundary. | A separate locker for each team |
| Medallion schemas | One schema per layer: `bronze` (raw as Delta), `silver` (clean, conformed), `gold` (business-ready). `raw` only holds the landing volume. | Ore, refined metal, finished parts |
| Read/write storage credential | Like scenario 01's credential, but the IAM role may also write and delete. Needed because Databricks writes managed table files. | A key that opens and locks the door |
| Service principal | A non-human identity that runs jobs, so production does not depend on your personal account | A robot employee |
| OAuth user-to-machine (U2M) | The CLI opens your browser, you sign in, and it stores a short-lived token. No long-lived personal access token to leak. | A visitor badge that expires each day |
| Branch ruleset | GitHub rules that protect `main`: no force push, no deletion, changes only through pull requests | A locked front door with a doorbell |

## Objects created

| Name | Platform | Type | Purpose |
| --- | --- | --- | --- |
| `DBX_Airlines_Use_Case` | GitHub | Public repository | All code and guides for this project |
| `protect-main` | GitHub | Branch ruleset | Protects `main` |
| `dbx-airlines/landing/` | AWS | S3 prefix | Raw files from every source |
| `dbx-airlines/managed/` | AWS | S3 prefix | Managed table storage for catalog `airlines` |
| `dbx-airlines-uc-policy` | AWS | IAM policy | Read, write and delete under `dbx-airlines/` only |
| `dbx-airlines-uc-role` | AWS | IAM role | The identity Unity Catalog assumes |
| `airlines_s3_credential` | Databricks | Storage credential | Registers the role |
| `airlines_landing_location` | Databricks | External location | Governs the landing prefix |
| `airlines_managed_location` | Databricks | External location | Governs the managed prefix |
| `airlines` | Databricks | Catalog | This project's catalog |
| `raw`, `bronze`, `silver`, `gold` | Databricks | Schemas | Medallion layers |
| `airlines.raw.landing` | Databricks | External volume | Read landing files by path |
| `airlines-jobs-sp` | Databricks | Service principal | Runs jobs and pipelines from L1 on |

## Step-by-step guide

### Step 1. Create the GitHub repository

**Goal.** A public repository for this project.

**Why.** One repository per project keeps history, pull requests and later CI/CD (L8) focused. Public works on GitHub Free and shows your work to recruiters, so **never commit secrets**. Step 2 adds ignore rules for that.

**Do it.** On GitHub, click **New repository**:

| Setting | Value |
| --- | --- |
| Name | `DBX_Airlines_Use_Case` |
| Visibility | Public |
| Add a README, .gitignore or license | No. The folder on your PC already has files, and an empty remote avoids a merge conflict on the first push. |

**Verify.** The repository page shows "Quick setup" with an HTTPS URL.

**If it fails.** If you accidentally added a README on GitHub, the first push in step 3 is rejected. Run `git pull --rebase origin main` once, then push again.

### Step 2. Initialize Git locally and add ignore rules

**Goal.** Turn `D:\solo-leveling-data-engineer\DBX_Airlines_Use_Case` into a Git repository.

**Why.** Same as your previous repository. The ignore list now also covers files this project will create: Databricks CLI and bundle state, dbt artifacts, Terraform state, and local data samples, which can be large.

**Do it.** In Git Bash:

```bash
cd /d/solo-leveling-data-engineer/DBX_Airlines_Use_Case
git init -b main
git config user.name "AdamNevriyanto"
git config user.email "<id>+<username>@users.noreply.github.com"
```

`git config` without `--global` sets the identity for this repository only.

**Which email?** Use your GitHub **no-reply** address, shown in GitHub **Settings > Emails** under "Keep my email addresses private". Every commit stores its author email, and in a public repository anyone can read it. Also enable **Block command line pushes that expose my email**, so GitHub rejects a push that would leak your real address.

Create `.gitignore` in the folder root with this content:

```gitignore
# Secrets and local environment
.env
.env.*
!.env.example
*.pem
*.key

# Python
.venv/
venv/
__pycache__/
*.py[cod]
.pytest_cache/

# Databricks CLI and bundles
.databricks/

# dbt
target/
dbt_packages/
logs/

# Terraform
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
!example.tfvars

# Local data samples (raw data lives in S3, not Git)
data/
*.csv
*.zip
*.parquet
!dbt/seeds/*.csv

# OS and editor
.DS_Store
Thumbs.db
.vscode/
```

**What the new rules mean.**

- `.databricks/` holds bundle deployment state. It is machine-specific.
- `target/`, `dbt_packages/` and `logs/` are generated by dbt on every run.
- `*.tfstate` can contain secrets in plain text. Never commit it; L8 stores Terraform state remotely.
- `*.csv`, `*.zip`, `*.parquet` stop you from committing a 200 MB BTS file by accident.
- `!dbt/seeds/*.csv` is an exception: the `!` re-includes files. dbt seeds in L6 are small CSV files that belong in Git.

**Verify.** `git status` lists `.gitignore`, `README.md` and `L0-setup/` as untracked. Confirmed by the owner on December 30, 2026.

**If it fails.** If `git status` says "not a git repository", you are in the wrong folder; check with `pwd`.

**What happened.** The first `git status` showed only `L0-setup/` and `README.md`: the `.gitignore` file had not been created. It was then created from Git Bash with a heredoc, which also avoids Notepad saving it as `.gitignore.txt`:

```bash
cat > .gitignore <<'EOF'
# ...the rules above...
EOF
```

`cat > .gitignore` writes everything between `<<'EOF'` and the closing `EOF` line into the file. Quoting `'EOF'` stops Bash from expanding `$` or backticks inside the text.

### Step 3. First commit and push

**Goal.** Get the roadmap and this guide onto GitHub.

**Why.** `main` has no commits yet, so you cannot open a pull request against it. The first commit goes straight to `main`. The ruleset in step 4 applies to everything after.

**Do it.**

```bash
git add .gitignore README.md L0-setup/README.md
git status
git commit -m "chore: initialize repository with roadmap and L0 guide"
git remote add origin https://github.com/AdamNevriyanto/DBX_Airlines_Use_Case.git
git push -u origin main
```

**Verify.** The GitHub page renders the README, including the Mermaid diagram. The owner confirmed the push on December 30, 2026, and that `git log -1 --format="%h %an <%ae>"` shows the no-reply email.

**If it fails.** `remote origin already exists` means you ran `git remote add` twice. Check with `git remote -v`.

### Step 4. Protect the main branch

**Goal.** Same protection as your previous repository.

**Why.** From now on, every level arrives through a branch and a pull request. That builds the habit L8 automates with CI checks.

**Do it.** In **Settings > Rules > Rulesets > New branch ruleset**:

| Setting | Value | Why |
| --- | --- | --- |
| Name | `protect-main` | |
| Enforcement | Active | |
| Target | Default branch | |
| Restrict deletions | Enabled | Nobody deletes `main` |
| Block force pushes | Enabled | History on `main` cannot be rewritten |
| Require a pull request before merging | Enabled, 0 approvals | You work alone, so you can merge your own PRs |
| Require linear history | Enabled (new) | Allows only squash or rebase merges, so `main` reads as one commit per level |
| Required status checks | Disabled until L8 | No CI exists yet |

**Verify.** The ruleset list shows `protect-main` as **Active**, targeting `main`. Confirmed by the owner on December 30, 2026. The real test comes in step 12: a direct push to `main` would be rejected, so you go through a pull request.

**If it fails.** If a direct push to `main` succeeds later, check that enforcement is **Active**, not **Evaluate**.

### Step 5. Create the S3 prefixes

**Goal.** Two separate areas for this project in the shared bucket.

**Why.** Landing and managed storage must not overlap. Unity Catalog refuses overlapping external locations, and keeping raw files apart from table files means you can apply different lifecycle rules later, such as moving old landing files to cheaper storage.

**Do it.** In the S3 console, in `de-use-cases`, create:

```text
s3://de-use-cases/dbx-airlines/landing/
s3://de-use-cases/dbx-airlines/managed/
```

**Verify.** Both appear as folders. Confirmed on December 30, 2026.

**If it fails.** No common errors.

### Step 6. Create the read/write IAM policy

**Goal.** A policy that can read, write and delete only under `dbx-airlines/`.

**Why.** Scenario 01's role was read-only. Managed tables need Databricks to write data files, and to delete old ones when you run `VACUUM`. The prefix limit keeps this role from touching your other scenarios.

**Do it.** In **IAM > Policies > Create policy > JSON**, create `dbx-airlines-uc-policy`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "GetBucketRegion",
      "Effect": "Allow",
      "Action": "s3:GetBucketLocation",
      "Resource": "arn:aws:s3:::de-use-cases"
    },
    {
      "Sid": "ListProjectFiles",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::de-use-cases",
      "Condition": {
        "StringLike": {
          "s3:prefix": ["dbx-airlines/", "dbx-airlines/*"]
        }
      }
    },
    {
      "Sid": "ReadWriteProjectFiles",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::de-use-cases/dbx-airlines/*"
    }
  ]
}
```

**What is new compared with scenario 01.**

- `s3:PutObject` writes files. `s3:DeleteObject` removes them.
- One statement covers both prefixes, because both sit under `dbx-airlines/`.
- `s3:GetBucketLocation` has its own statement with no condition, because that call carries no prefix. `s3:ListBucket` is limited to the project prefix. In scenario 01 a wrong `s3:prefix` value failed the **Read** check, so double-check the spelling `dbx-airlines/`.
- File events permissions (SNS and SQS) are not here yet. L3 adds them when we build triggers, so you see exactly what they are for.

**Verify.** The policy is created. Confirmed on December 30, 2026.

**Interview check.** *Why does `s3:GetBucketLocation` get its own statement?* Condition keys only apply to actions whose requests carry that key. `GetBucketLocation` is a bucket-level call with no `s3:prefix`, so under a prefix condition it would never match and would be implicitly denied. `ListBucket` does carry a prefix, so there the condition really limits listing. Leaving it unconditioned is safe: it only reveals the bucket's region.

### Step 7. Create the IAM role and storage credential

**Goal.** Register a read/write role in Unity Catalog.

**Why and how.** Same three-part dance as scenario 01, steps 5 to 8: create the role with a placeholder External ID, create the credential to get the real External ID, then fix the trust policy and add self-assume.

**Do it.**

1. In IAM, create role `dbx-airlines-uc-role` with a custom trust policy. Use the same Unity Catalog master role ARN as scenario 01 and External ID `0000`. Attach `dbx-airlines-uc-policy`.
2. In Databricks, **Catalog > External data > Credentials > Create credential**:

   | Setting | Value |
   | --- | --- |
   | Name | `airlines_s3_credential` |
   | Type | AWS IAM Role |
   | IAM role ARN | ARN of `dbx-airlines-uc-role` |
   | Limit to read-only use | **Disabled**. This is the big difference from scenario 01. |

3. Copy the External ID. In IAM, replace `0000` with it, add the role's own ARN as a trusted principal, and add inline policy `dbx-airlines-allow-self-assume` allowing `sts:AssumeRole` on the role's own ARN.

**Verify.** **Validate Configuration** on the credential passes. Confirmed by the owner on December 30, 2026.

**If it fails.** Failed External ID check: you pasted the ID from the wrong credential. Failed self-assume check: the role's own ARN is missing from the trust policy.

### Step 8. Create the two external locations

**Goal.** Let Unity Catalog govern both prefixes.

**Do it.** **Catalog > External data > External locations > Create**, twice:

| Name | URL | Credential | Read only |
| --- | --- | --- | --- |
| `airlines_landing_location` | `s3://de-use-cases/dbx-airlines/landing/` | `airlines_s3_credential` | No |
| `airlines_managed_location` | `s3://de-use-cases/dbx-airlines/managed/` | `airlines_s3_credential` | No |

Leave **File events** off for now; L3 turns them on for landing.

**Why landing is not read-only.** L1 and L2 write extracted files into landing from notebooks. In production, landing is often written only by the source system and read-only for Databricks.

**Verify.** **Test connection** passes all checks, including **Write** and **Delete**, on both. Confirmed on December 30, 2026.

**Interview check.** *One credential serves both locations. How would you split it in production?* Two layers. Per **environment**: separate buckets (or AWS accounts) for dev and prod, each with its own policies, keys and lifecycle rules. Per **purpose** inside each environment: a read-only credential for landing, so a notebook bug can never overwrite or delete raw source files (your only way to replay history), and a read/write credential for managed storage, which Databricks must write and `VACUUM`.

**If it fails.** A failed **Read** or **List** check usually means a typo in the `s3:prefix` values of `dbx-airlines-uc-policy`.

### Step 9. Create the catalog, schemas and volume

**Goal.** The `airlines` catalog with its own managed storage and one schema per layer.

**Why.**

- **Own managed location:** every managed table in this catalog is stored under `dbx-airlines/managed/`. You can see this project's storage cost on its own and delete it cleanly.
- **One schema per layer:** grants become simple. For example, analysts get `SELECT` on `gold` only. It also matches how SDP and dbt target schemas later.
- **`raw` schema:** only holds the landing volume, so file access and table access are granted separately.

**Do it.** In a SQL editor or notebook on Serverless:

```sql
CREATE CATALOG IF NOT EXISTS airlines
  MANAGED LOCATION 's3://de-use-cases/dbx-airlines/managed/'
  COMMENT 'DBX Airlines Use Case: flights, bookings, live positions';

CREATE SCHEMA IF NOT EXISTS airlines.raw    COMMENT 'Landing files exposed as volumes';
CREATE SCHEMA IF NOT EXISTS airlines.bronze COMMENT 'Raw data as Delta, append-only, with ingestion metadata';
CREATE SCHEMA IF NOT EXISTS airlines.silver COMMENT 'Cleaned, typed, deduplicated, conformed';
CREATE SCHEMA IF NOT EXISTS airlines.gold   COMMENT 'Business-ready aggregates and star schema';

CREATE EXTERNAL VOLUME IF NOT EXISTS airlines.raw.landing
  LOCATION 's3://de-use-cases/dbx-airlines/landing/'
  COMMENT 'Raw source files: BTS, Postgres extracts, API dumps';
```

**What each part means.**

- `MANAGED LOCATION` sets the catalog's storage root. You need the `CREATE MANAGED STORAGE` privilege on `airlines_managed_location`; as the location's owner you have it.
- `IF NOT EXISTS` makes the statement safe to re-run. Without it, a second run fails with "already exists".
- Schemas inherit the catalog's managed location, so tables in `bronze`, `silver` and `gold` all land under `dbx-airlines/managed/`.
- `EXTERNAL VOLUME` points at a path you control. Files you upload there stay yours.

**Verify.**

```sql
DESCRIBE CATALOG EXTENDED airlines;
SHOW SCHEMAS IN airlines;
LIST '/Volumes/airlines/raw/landing/';
```

The catalog shows the managed `Storage Root`, five schemas appear (including `information_schema`), and `LIST` returns an empty result without an error. Confirmed by the owner on December 30, 2026.

**If it fails.** `PERMISSION_DENIED ... CREATE MANAGED STORAGE`: you are not the owner of `airlines_managed_location`. Grant yourself the privilege on it.

### Step 10. Create the service principal and grant access

**Goal.** A non-human identity that runs jobs from L1 on.

**Why.** If a job runs as you, it breaks when your account changes, and it can do everything you can. A service principal has only the rights it needs. You did this per scenario before; here one service principal serves the whole project, and later levels add grants as they need them.

**Do it.**

1. In the account console, **User management > Service principals > Add**: `airlines-jobs-sp`. Add it to `dbx-workspace` with the **Workspace access** entitlement.
2. Grant the minimum for L1:

Replace `<application-id>` with the service principal's **Application ID**, a UUID shown on its page in the account console:

```sql
GRANT USE CATALOG ON CATALOG airlines TO `<application-id>`;
GRANT USE SCHEMA, READ VOLUME ON SCHEMA airlines.raw TO `<application-id>`;
GRANT USE SCHEMA, CREATE TABLE, SELECT, MODIFY ON SCHEMA airlines.bronze TO `<application-id>`;
GRANT USE SCHEMA, CREATE TABLE, SELECT, MODIFY ON SCHEMA airlines.silver TO `<application-id>`;
GRANT USE SCHEMA, CREATE TABLE, SELECT, MODIFY ON SCHEMA airlines.gold TO `<application-id>`;
```

**What each privilege means.**

- `USE CATALOG` and `USE SCHEMA` let it see inside; on their own they grant no data access.
- `READ VOLUME` on a schema covers every volume in it, now and in future.
- `CREATE TABLE` creates tables; `MODIFY` inserts, updates, deletes and merges; `SELECT` reads.
- Grants on a schema apply to all current and future tables in it. That is called inheritance.
- **Application ID, not display name, not numeric ID.** In SQL, Unity Catalog identifies a service principal only by its Application ID, because display names are not unique. The numeric **ID** on the same page is the internal SCIM record ID for admin APIs. Users are different: their email is unique, so grants use it.
- The backticks are required: the UUID contains hyphens, which SQL would read as minus signs.

**Verify.**

```sql
SHOW GRANTS `<application-id>` ON SCHEMA airlines.silver;
```

It shows `USE SCHEMA`, `CREATE TABLE`, `SELECT` and `MODIFY`. Confirmed by the owner on December 30, 2026.

**If it fails.** Granting to the display name `airlines-jobs-sp` fails: expected, use the Application ID. If the Application ID fails too, the service principal is not added to the workspace.

**Interview check.** *Why run jobs as a service principal instead of as yourself, an admin?* Owner's answer: the job should run as a robot, not a person, so it does not break when someone resigns or leaves the project, and it gets only least-privilege access. One more point worth adding: **auditability**. Audit logs and table history show the service principal for every automated change, so you can tell pipeline writes from human ones.

### Step 11. Install and authenticate the Databricks CLI

**Goal.** Run Databricks commands from your PC. L8 needs this for bundles, and it is handy from L1 on.

**Why.** Everything you click in the UI can be scripted with the CLI. Scripts can be reviewed, versioned and run by CI.

**Do it.** In Command Prompt or PowerShell:

```powershell
winget install Databricks.DatabricksCLI
```

Close and reopen the terminal so the new `databricks` command is found, then:

```powershell
databricks -v
databricks auth login --host https://<your-workspace-url> --profile airlines
databricks current-user me --profile airlines
databricks catalogs get airlines --profile airlines
```

**What each command means.**

- `winget install` downloads and installs the CLI. `Databricks.DatabricksCLI` is the package ID.
- `databricks -v` prints the version. It must be 0.205.0 or newer; the old Python `databricks-cli` package is a different, retired tool.
- `auth login` opens your browser for OAuth (U2M). `--host` is your workspace URL. `--profile airlines` saves the settings under that name in `%USERPROFILE%\.databrickscfg`, so later commands can pick it with `--profile airlines`. Without `--profile`, the CLI asks for a name.
- `current-user me` shows who you are signed in as.
- `catalogs get airlines` proves the CLI can read Unity Catalog.

**Verify.** The last command prints JSON with `"name": "airlines"` and your `storage_root`. Confirmed by the owner on December 30, 2026.

**If it fails.** `databricks` not recognized: reopen the terminal. Browser does not open: copy the URL the CLI prints.

> **Security.** `.databrickscfg` and the token cache live in your user profile, outside the repository. Never copy them into the project folder.

### Step 12. Open your first pull request

**Goal.** Record what really happened in this level, through a pull request.

**Do it.** After you send me your results, I update this README with confirmed values and any errors you hit. Then:

```bash
git switch -c docs/l0-setup
git add L0-setup/README.md README.md
git commit -m "docs: record L0 setup results"
git push -u origin docs/l0-setup
```

On GitHub, open a pull request into `main`, use **Squash and merge**, then:

```bash
git switch main
git pull --ff-only origin main
git branch -d docs/l0-setup
```

`git branch -d` deletes the local branch. `-d` refuses if the branch is not merged; with squash merges Git may not recognize it as merged, so use `-D` (force) only after you have checked the PR is merged on GitHub.

**Verify.** `main` on GitHub shows one squashed commit for this PR.

## Troubleshooting summary

| Error or symptom | Cause | Fix |
| --- | --- | --- |
| `git status` lists only `L0-setup/` and `README.md` | `.gitignore` was never created | Create it from Git Bash with a heredoc (step 2) |
| `GRANT` to the display name `airlines-jobs-sp` fails | Unity Catalog SQL identifies service principals by Application ID only; display names are not unique | Use the Application ID (UUID) in backticks |

## Optional: the Terraform view

Everything in steps 5 to 10 can be declared in Terraform with the `aws` and `databricks` providers. The resource names map one to one:

| UI step | Terraform resource |
| --- | --- |
| IAM policy and role | `aws_iam_policy`, `aws_iam_role` |
| Storage credential | `databricks_storage_credential` |
| External locations | `databricks_external_location` |
| Catalog, schemas, volume | `databricks_catalog`, `databricks_schema`, `databricks_volume` |
| Service principal and grants | `databricks_service_principal`, `databricks_grants` |

We build it by hand first so you understand each object. L8 extras rewrites this level as Terraform, which is how a platform team would manage it.

## Production notes

- **One catalog per project or domain, with its own managed location.** Clean ownership, cost and cleanup.
- **Prefer managed tables.** Unity Catalog handles file layout, and features like predictive optimization only work on managed tables.
- **Separate landing from managed storage.** Never let a human write into managed storage.
- **Split credentials by purpose in production.** Here one read/write role serves both locations to keep things simple. A stricter setup uses a read-only role for landing and a read/write role for managed storage.
- **Jobs run as service principals, never as people.**
- **In real companies, dev and prod are separate catalogs** (`airlines_dev`, `airlines_prod`) or separate workspaces. L8 introduces this with bundle targets.

## Cleanup and cost

Nothing in L0 costs money while idle except tiny S3 storage. Keep everything; every later level uses it.

## Self-check questions

<details>
<summary>1. Why does the catalog get its own MANAGED LOCATION instead of using the metastore default?</summary>

It keeps this project's table files in one known S3 prefix. You can see the project's storage cost, apply lifecycle rules, and delete it cleanly. Many metastores also have no default storage, in which case a catalog location is required.
</details>

<details>
<summary>2. Why must the landing and managed prefixes not overlap?</summary>

Unity Catalog does not allow overlapping external locations, and a managed table's files must never be visible through a volume or external path, where someone could change them outside Delta's transaction log.
</details>

<details>
<summary>3. The credential in scenario 01 was read-only. What breaks if airlines_s3_credential were read-only too?</summary>

Creating any managed table in `airlines` fails, because Databricks cannot write data files to the managed location. `VACUUM` could not delete old files either.
</details>

<details>
<summary>4. Why grant on schemas rather than on each table?</summary>

Schema grants are inherited by all current and future tables. New tables in later levels work for the service principal without extra grants, and the grant list stays short and auditable.
</details>

<details>
<summary>5. Why does the CLI use OAuth instead of a personal access token?</summary>

OAuth tokens are short-lived and refreshed automatically after a browser sign-in. A personal access token is a long-lived password that is easy to leak in a script or a commit.
</details>

## Interview quiz

Asked on December 30, 2026, after L0 was merged. No hints were given before answering. Scores: 1 partial, 2 good, 3 partial, 4 missed, 5 passed.

<details>
<summary>1. Managed vs external table: what happens on DROP, and which is the default choice?</summary>

**Owner's answer (partial).** Managed is managed by Databricks; external data is stored in cloud storage and Databricks only reads it. Dropping a managed table deletes the data; dropping an external table only removes metadata.

**Model answer.** Both store data in **your** cloud storage; the difference is who owns the files' lifecycle. Unity Catalog owns managed table files: it picks the path, and `DROP TABLE` deletes the data, after a retention period during which `UNDROP` can restore it. An external table points at a path you own; `DROP` removes only the metadata. External tables are **not** read-only: Databricks can write to them. Default to managed: you get predictive optimization, automatic file cleanup and simpler governance. Use external only when another system must read or write the same files by path.
</details>

<details>
<summary>2. A teammate wants to write Parquet files straight into the managed S3 prefix with boto3. What is wrong, and how is it prevented?</summary>

**Owner's answer (good).** The managed path is only for Databricks to manage table data, so developers should not touch it; Unity Catalog governance stops users from writing directly.

**Model answer.** A Delta table is the files **plus** the transaction log in `_delta_log`. Files written outside the log are invisible to readers, or, if they overwrite existing files, corrupt the table, breaking ACID guarantees. `VACUUM` may also delete them as unreferenced. Prevention happens at two layers: in **AWS**, no human or application role gets S3 write on the managed prefix; only the Unity Catalog role does. In **Unity Catalog**, managed storage cannot be exposed as a volume or external table, so nobody gets path-based access through Databricks either.
</details>

<details>
<summary>3. A user has USE CATALOG and USE SCHEMA on airlines.silver and nothing else. What can they do?</summary>

**Owner's answer (partial).** They need SELECT or read privilege.

**Model answer.** Almost nothing. `USE CATALOG` and `USE SCHEMA` are "pass through the door" privileges: required, but they give no access on their own. The user cannot read any data and, without a privilege on a table (or `BROWSE`), does not even see the tables in listings. To query a table they need all three: `USE CATALOG` on `airlines`, `USE SCHEMA` on `silver`, and `SELECT` on the table or on the schema, which is inherited by every table in it.
</details>

<details>
<summary>4. You pushed an AWS access key to a public repo 10 minutes ago. What do you do, in order?</summary>

**Owner's answer (missed).** Restore the repository to the version before the last commit.

**Model answer.** Rewriting Git history does **not** fix it. Bots scan public GitHub within seconds to minutes, so assume the key is already stolen. The order:

1. **Deactivate and delete the key** in IAM immediately. This is the only step that stops the damage.
2. **Investigate.** Check CloudTrail for calls made with that key, and Billing for unexpected resources such as crypto-mining instances in other regions. Remove anything that is not yours.
3. **Rotate.** If something legitimately needed the key, create a new one and store it in a secrets manager, never in code.
4. **Clean the history** with `git filter-repo` or BFG, then force-push (temporarily allowing it in the ruleset). This is cleanup, not protection.
5. **Prevent it next time.** Keep GitHub secret scanning and push protection on, which blocks most known key formats before the push lands. Prefer no long-lived keys at all: IAM roles, and OIDC for CI.
</details>

<details>
<summary>5. In L8, GitHub Actions must deploy to Databricks with no human present. How should it authenticate, and why not a personal access token?</summary>

**Owner's answer.** Pass.

**Model answer.** CI is a machine, so it uses a **service principal**, never a person's identity. Two options:

- **OAuth machine-to-machine (M2M):** the service principal gets an OAuth client ID and secret, stored as GitHub Actions secrets. The CLI exchanges them for a short-lived token on each run.
- **Workload identity federation (OIDC), best:** GitHub issues a signed token for each workflow run, and Databricks trusts GitHub's tokens for that repository and branch through a federation policy. **No secret is stored at all.**

A personal access token belongs to a human: it carries all of that person's permissions, often lives for months, breaks when they leave, and makes the audit log show the person instead of the pipeline. L8 sets up federation step by step.
</details>

## Next level

L1: Batch medallion on flight data. You download BTS on-time data, land it in `airlines.raw.landing`, and build bronze, silver and gold tables while learning how Delta Lake guarantees ACID transactions.

## References

- [Databricks CLI install](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install)
- [Databricks CLI tutorial and authentication](https://docs.databricks.com/aws/en/dev-tools/cli/tutorial)
- [Manual S3 external location setup](https://docs.databricks.com/aws/en/connect/unity-catalog/cloud-storage/s3/s3-external-location-manual)
