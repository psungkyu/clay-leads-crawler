---
name: clay-leads-crawler
description: Use this skill whenever the user wants to find potential leads or companies on Clay (clay.com), filter them by business criteria (ARR, industry, company size, etc.), exclude people with prior work history at target companies, export the results as CSV, and upload to Google Drive. Trigger when the user mentions Clay leads, finding target companies, lead filtering, exporting contacts to Drive, or says things like "find leads on Clay", "pull companies from Clay", "get B2B leads from Clay and upload to Drive", "open Clay workspace and find prospects".
---

## Overview

Three-phase workflow:
1. **Access** — Open Clay and navigate to the right workspace
2. **Find & Filter** — Search for potential companies using given criteria, exclude prior employees
3. **Export & Upload** — Save as CSV and upload to Google Drive

---

## Phase 1: Access Clay Workspace

1. Navigate to [clay.com](https://clay.com) and log in
2. **If a company name or folder name is provided:**
   - Search for the existing workspace folder matching that name
   - Open it and confirm the workspace with the user before proceeding
3. **If no name is provided:**
   - Create a new workspace
   - Ask the user what to name it

---

## Phase 2: Find & Filter Potential Companies

### Step 1 — Apply Company Criteria
Ask the user for filtering criteria before running the search. Common examples:

| Criteria | Example Value |
|----------|---------------|
| ARR | Below $1B |
| Industry | B2B Software |
| Company size | 10–500 employees |
| Geography | US, Korea, etc. |
| Funding stage | Seed, Series A, etc. |
| Tech stack | (if relevant) |

Apply all given criteria as filters in the Clay table.

### Step 2 — Exclude Prior Employees
For each person in the results:
- Check their work history (via Clay enrichment or LinkedIn data)
- **Remove any contact who has previously worked at one of the target/selected companies**
- This prevents re-contacting people who already know the company

### Step 3 — Review with User
Before exporting, show a summary:
```
Found: {total_count} companies
After filtering: {filtered_count} companies
Excluded (prior employees): {excluded_count}
```
Confirm with user before export.

---

## Phase 3: Export CSV & Upload to Google Drive

### Export
- Export the final filtered table from Clay as a CSV file
- Filename format: `clay_leads_{company_or_topic}_{YYYY-MM-DD}.csv`

### Upload to Google Drive
- Use the Google Drive API or ask the user to specify the target folder
- Upload the CSV to the designated Drive folder
- If a folder path is given (e.g., `Leads/2026/Clay`), navigate to or create it
- After upload, share the Drive link with the user

### Confirmation
```
✓ Exported: clay_leads_{name}_{date}.csv  ({count} rows)
✓ Uploaded to Google Drive: {folder_path}
   Drive link: {url}
```

---

## Inputs to Ask the User

Before starting, confirm:
- [ ] Company name or folder name (if using existing workspace)
- [ ] Filtering criteria (ARR, industry, size, geography, etc.)
- [ ] List of companies whose ex-employees should be excluded
- [ ] Google Drive target folder path

---

## Error Handling

- Clay login fails → ask user to re-authenticate or provide session token
- No companies match criteria → relax one filter at a time and ask user
- Google Drive upload fails → save CSV locally to `output/clay-leads/` and share path
- Enrichment data missing for some contacts → flag them separately, don't silently drop
