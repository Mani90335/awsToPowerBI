# AI Usage Dashboard: Prisma Cloud → Power BI
### A step-by-step guide (static first, dynamic second)

---

## 0. The big picture

You're building this in two phases, and that's the right call:

- **Phase 1 (now): Static dashboard** — manually export data from Prisma Cloud, clean it in Power BI, build the visuals. This gets something in front of your team fast and lets you nail the design without worrying about pipelines yet.
- **Phase 2 (later): Dynamic dashboard** — same visuals, but the data refreshes on its own by pulling from the Prisma Cloud API on a schedule.

Both phases need the same underlying question answered first: **what exactly are you pulling, and how do you identify who/where it's used?** So let's start there.

---

## 1. Understand what Prisma Cloud can tell you about AI resources

You've already found the right starting point — Asset Inventory filtered to AWS Bedrock, SageMaker, and Comprehend. For each resource, Prisma Cloud's asset detail view typically gives you:

- **Resource identity**: resource ID/ARN, resource type (e.g. `aws-sagemaker-notebook-instance`, `aws-bedrock-*`, `aws-comprehend-*`), name
- **Location**: AWS account ID/name, region, VPC (if applicable)
- **Ownership/ context**: tags (this is where "who owns it" usually lives — if your org tags resources with `Owner`, `Team`, `CostCenter`, etc.), creation timestamp
- **Config details**: encryption status, network exposure, IAM role attached, model access (for Bedrock — which foundation models are enabled)

**Click into one resource of each type right now** and look at the "Resource JSON" or "Config" tab — that's the raw data Prisma Cloud stores, and it tells you exactly which fields will be available for export. This matters because AWS Bedrock/SageMaker/Comprehend are newer service categories, so field coverage can vary by Prisma Cloud version — better to confirm in your tenant than assume.

### Finding "who/where" specifically

Prisma Cloud's inventory alone often won't tell you *which person or application* is calling these services — it tells you the resource exists and its config, not who's using it day-to-day. To get the "who," you generally need to combine two things:

1. **Tags on the resource** (if your org enforces tagging) — gives you team/owner at a glance, no extra work.
2. **Identity & activity data** — Prisma Cloud has an **Identity-Access / IAM module** (sometimes called "Access Explorer" or "Identity Security" depending on your license tier) that maps which IAM users/roles *can* access a resource. For who *actually* called it (e.g., who invoked a Bedrock model), that's a CloudTrail question:
   - Prisma Cloud's **Investigate** tab can run queries against ingested CloudTrail-derived event data (check if your tenant has this enabled — it depends on your Prisma Cloud license/add-ons).
   - If not available in Prisma Cloud, pull it directly from **AWS CloudTrail**, filtering for event names like `InvokeModel`, `CreateNotebookInstance`, `DetectSentiment`, etc., and looking at the `userIdentity` field for the caller (IAM user/role/assumed-role session).

**Practical recommendation for your dashboard:** treat "resource inventory" (what exists, where) and "usage/activity" (who's calling it, how often) as two separate data sources that you'll merge later. Phase 1 static dashboard can start with just inventory + tags. Add CloudTrail-based usage in a later iteration — don't block your first dashboard on it.

---

## 2. Getting the static data out of Prisma Cloud

Two ways, both fine for a static/manual dashboard:

### Option A — Export from the UI (easiest, no API needed)
1. Go to **Inventory** (or **Assets**) in the Prisma Cloud console.
2. Apply your filters: Cloud Type = AWS, Service = Bedrock / SageMaker / Comprehend (or however your tenant's filter labels them).
3. Look for an **Export** button (usually top-right of the asset table) — exports the filtered list as CSV.
4. Repeat per service if the UI doesn't let you multi-select services in one export, or export once with all three selected if it supports that.

### Option B — Pull via the Prisma Cloud REST API
Useful even for a "static" dashboard if you want a repeatable script instead of manual clicks each time. Prisma Cloud's API generally works like this:

1. **Authenticate**: `POST` to `/login` on your tenant's API root (e.g. `https://api<X>.prismacloud.io`, the exact number depends on your tenant — check **Settings → System → Utilities** or your onboarding docs for your API root URL) with your **Access Key ID** and **Secret Key** (generate these under **Settings → Access Control → Access Keys** — you'll need a role with Asset Inventory read permission). This returns a token (JWT) valid for a limited time.
2. **Query assets**: use the search/inventory endpoint with an RQL (Resource Query Language) query, e.g. something like:
   ```
   config from cloud.resource where cloud.type = 'aws' AND cloud.service IN ('Bedrock','SageMaker','Comprehend')
   ```
   The safest way to get the *exact* correct RQL syntax for your tenant: build the filter in the **Investigate** tab of the UI using the dropdowns, run it, and Prisma Cloud will show you the equivalent RQL string — copy that instead of guessing field names, since exact service/type identifiers can differ by cloud provider version.
3. **Response**: JSON array of resources — same fields as the UI export, just structured for scripting.

For Phase 1, honestly, **Option A (manual CSV export) is enough** — don't over-engineer this yet. Save Option B's exact syntax for Phase 2 when you actually need automation.

---

## 3. Phase 1: Building the static dashboard in Power BI (beginner steps)

### Step 1 — Get Power BI Desktop
Download **Power BI Desktop** (free) from Microsoft if you haven't already. This is where you build; the Power BI **Service** (app.powerbi.com) is where you publish/share later.

### Step 2 — Import your data
1. Open Power BI Desktop → **Get Data** → **Text/CSV**.
2. Select each exported CSV (Bedrock, SageMaker, Comprehend — or one combined file).
3. Click **Transform Data** (not "Load" yet) — this opens **Power Query Editor**, where you clean data *before* it hits your report.

### Step 3 — Clean the data in Power Query
This is the step beginners skip and regret. For each table:
- Remove columns you don't need (raw JSON blobs, internal IDs you won't visualize).
- Fix data types (dates as Date, not Text; make sure region/account columns are Text).
- If you have three separate exports (Bedrock/SageMaker/Comprehend), add a **"Service" column** to each (manually, via *Add Column → Custom Column*, e.g. `= "Bedrock"`) *before* combining them — otherwise you can't tell them apart later.
- Use **Append Queries** to stack the three tables into one combined table (this works because after step above they now share a consistent schema: Resource ID, Account, Region, Service, Tags, Created Date, etc.).

### Step 4 — Model your data
- If you have a separate "accounts" or "teams" reference table (e.g., mapping AWS account ID → business unit), bring that in too and set up a relationship (Model view → drag Account ID from one table to the other).
- Keep it simple for v1: one flat combined table is fine to start.

### Step 5 — Build visuals
Suggested starter visuals for an AI usage dashboard:
- **Card visuals**: total AI resources, count by service (3 cards: Bedrock / SageMaker / Comprehend)
- **Bar chart**: resource count by AWS account or by region
- **Table/matrix**: resource name, service, account, region, owner tag, created date — sortable/filterable detail view
- **Slicers**: Service, Region, Account, Owner/Team — so viewers can filter interactively
- If you get owner/team tags populated: a bar chart of "AI resource count by team" is usually the most useful thing for a security/governance audience — it answers "who's actually using this."

### Step 6 — Publish and share
- **Home → Publish** to your organization's Power BI workspace.
- Since this is static, note the "last updated" date on the report itself (a text box with today's date) so viewers know it's a snapshot, not live.

That's a complete Phase 1 deliverable — a real dashboard your team can look at today.

---

## 4. Phase 2: Making it dynamic

Here's where it gets more architecture-y. The core idea: **instead of you manually exporting CSVs, something automated pulls from the Prisma Cloud API on a schedule and Power BI refreshes from that.**

You have three realistic paths, roughly in order of "how much infrastructure you need to stand up":

### Path A — Power BI's own scheduled refresh, pulling straight from the API (least infra)
- In Power Query, instead of importing a CSV, use **Get Data → Web** and point it at the Prisma Cloud API endpoint, handling the login/token step via a Power Query function (this is doable but a bit fiddly — you typically write an M-language function that does the auth POST, grabs the token, then calls the search endpoint).
- Publish to Power BI Service, then set up **Scheduled Refresh** (Settings → Datasets → Scheduled Refresh) — up to 8x/day on Pro, more on Premium.
- **Catch**: credentials (Access Key/Secret) need to be stored securely — use Power BI's data source credentials, not hardcoded in the query. Also, Prisma Cloud's login tokens expire, so your M-code needs to re-authenticate each refresh, not reuse a cached token.
- **Best for**: keeping things entirely within Power BI, minimal extra tooling, good first automation step.

### Path B — A small script/pipeline that lands data in a database, Power BI connects to that (more robust)
- Write a small **Python script** (using the `requests` library, or Palo Alto's official `pan-python`/`prisma-cloud-python` SDK if available for your tenant) that authenticates, pulls the AI resource inventory (and optionally CloudTrail usage data), and writes it to a database — could be as simple as an Azure SQL DB, a SharePoint list, or even an S3 bucket with a CSV that Power BI's Gateway reads.
- Schedule the script (cron, AWS Lambda + EventBridge schedule, or Azure Function + Timer Trigger) to run daily/hourly.
- Power BI connects to that database/storage as its source, with scheduled refresh.
- **Best for**: once you also want to bring in CloudTrail "who/where" usage data — that's a bigger pull than the UI export handles well, and you'll want it landing somewhere queryable rather than re-fetched raw every time.
- This also decouples "data collection" from "dashboard refresh" — more resilient, easier to debug, and reusable if other tools (not just Power BI) need the same data later.

### Path C — Prisma Cloud's native integrations (check what's available)
- Some Prisma Cloud tenants support **scheduled exports to cloud storage** (e.g., S3) or SIEM/webhook integrations, depending on license tier. If your tenant has this, it can push data out on a schedule without you writing the pull logic — worth checking with your Prisma Cloud admin/account team before building Path B from scratch.

### My recommendation for your situation
Given you're a beginner to both tools: **do Path A first** once Phase 1 is solid — it's the smallest step up from what you already built, and it'll teach you the API auth flow. Move to **Path B** once you add CloudTrail-based "who's using it" data, since that's a heavier pull that benefits from landing in a proper store rather than being re-queried live every refresh.

---

## 5. A few gotchas worth knowing upfront

- **API rate limits**: Prisma Cloud's API has rate limits per tenant — don't poll too aggressively once you automate; daily or a few times a day is plenty for a usage dashboard.
- **Token expiry**: the `/login` token isn't permanent — any automation needs to re-authenticate, not just reuse a saved token indefinitely.
- **Tag hygiene drives your "who" story**: if resources aren't tagged with owner/team, your dashboard's "who's using this" answer will be thin no matter how good the pipeline is. Worth raising with your team as a parallel action item — enforcing tagging (or a tagging policy in Prisma Cloud itself) pays off fast.
- **On-prem/Gateway needs**: if your data source ends up somewhere not directly reachable by the Power BI cloud service (e.g., an internal DB), you'll need an **On-premises Data Gateway** installed for scheduled refresh to work.
- **Least privilege for the API key**: the Access Key you generate for this integration should only have Asset Inventory (read) permissions — don't reuse an admin-level key for a dashboard pipeline.

---

## Quick checklist to move forward

1. [ ] Confirm exact field names available for Bedrock/SageMaker/Comprehem in your tenant (check one resource's Config/JSON tab)
2. [ ] Export CSVs for all three services (Option A)
3. [ ] Build Phase 1 dashboard in Power BI Desktop, publish it
4. [ ] Separately, scope out CloudTrail-based "who's calling this" data — decide if that's Phase 1.5 or Phase 2
5. [ ] Once Phase 1 is approved by your team, prototype Path A (API + Power BI scheduled refresh) for dynamic v1
