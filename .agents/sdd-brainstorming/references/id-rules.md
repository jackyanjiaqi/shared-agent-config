# Feature ID & Directory Resolution Rules

## Table of Contents

- [New Requirement Flow](#new-requirement-flow) — generate a new FNNN ID and directory name
- [Update Existing Requirement Flow](#update-existing-requirement-flow) — select an existing feature directory

---

## New Requirement Flow

### 1. Get today's date

Format: `YYYYMMDD` (e.g. `20260317`)

### 2. Scan for existing features created today

Use the **`glob` tool** with BOTH patterns below (run in parallel):

- Pattern 1: `spec/feature_{TODAY}_F*` (active features)
- Pattern 2: `spec/archive/feature_{TODAY}_F*` (archived features)

Replace `{TODAY}` with the actual date string. If no matches are found (or directories don't exist), the result set is empty — this is normal for the first feature of the day.

### 3. Extract the next sequence number

From ALL matched folder names (both active and archived), extract the `FNNN` segment:

- Folder name format: `feature_YYYYMMDD_FNNN_topic`
- Extract `NNN` as an integer from each match (e.g. `feature_20260317_F002_auth` → `2`)
- Take the **maximum** value found
- Next sequence = **max + 1**, zero-padded to 3 digits
- If **no matches** found → next sequence = `001`

**Examples:**
| Existing folders | Next ID |
|---|---|
| (none) | F001 |
| feature_20260317_F001_auth | F002 |
| feature_20260317_F001_auth, feature_20260317_F003_upload | F004 |

### 4. Generate topic tag

AI generates a kebab-case English topic tag (max 5 words) based on the user's description.

### 5. Confirm with user

Compose the full directory name: `feature_{TODAY}_F{NNN}_{topic}`

Use `ask_user_question` to present the generated ID for confirmation
(e.g. "feature_20260317_F002_user-profile").

### 6. Execution method

用 `subagent` 工具执行以下提示：

> Read the file `references/id-rules.md` relative to this skill directory, then execute steps 1-5 of the New Requirement Flow. Return ONLY the next FNNN string (e.g. "F002"). Nothing else.

子代理返回单个 `FNNN` 字符串。然后自行生成 topic tag，并用 `ask_user_question` 与用户确认完整目录名（step 5）。

---

## Update Existing Requirement Flow

### 1. Scan active feature directories

用 `subagent` 工具执行以下提示：

> Use the `glob` tool with pattern "spec/feature_*" to find all active feature directories. Return the list of matched directory names, one per line. If none found, return "NONE".

### 2. Present selection to user

- If ≤4 features: list all as `ask_user_question` options
- If >4 features: show the 3-4 most recent as options; user can type the full name via "Other"

### 3. Preserve original date

Keep the original `YYYYMMDD` date from the selected folder name — do not update it.
