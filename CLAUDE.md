# CLAUDE.md — BuyEDU Codebase Guide

## Project Overview

**BuyEDU** (바이에듀) is a Korean academy integrated comparison and search service platform
(학원 통합 비교 검색 서비스 플랫폼). It was developed as a KDT (Korea Digital Training) PBL
project. The platform allows users to search, compare, review, and enroll in private education
academies (학원).

**Language:** The application UI and all documentation is in Korean. Column and file names are
in English.

---

## Repository Layout

```
BuyEDU/
├── CLAUDE.md                          # This file
├── README.md                          # One-line project description + slide deck link
├── 학원교습소정보_2022년12월31일기준.csv   # Academy raw data (Dec 2022)
├── ByeEDU_20230130.zip                # Archived snapshot
│
├── 01. 기획서/                         # Project planning documents (PPTX)
├── 02. 요구사항 정의/                   # Requirements specification (XLSX)
├── 03. 화면 설계/                      # UI/UX wireframes (PPTX, v0.5–v0.7)
├── 04 .DB 테이블 명세서/                # Database schema
│   ├── buyedu_db_scheme.sql           # MySQL DDL (canonical schema source)
│   ├── buyedu.mwb                     # MySQL Workbench model file
│   └── 물리ERD.png                    # Physical ERD diagram
├── 05. 매뉴얼/                         # Admin and user manuals (HWP)
├── 06. 테스트계획서/                    # Test plan documents
├── 07. 테스트결과서/                    # Test result reports
│
└── 08. 소스코드/buyedu/               # SOURCE CODE ROOT
    ├── index.html                     # Login page
    ├── register.html                  # User registration
    ├── password.html                  # Password reset
    ├── main.html                      # Dashboard (charts + summary cards)
    ├── academy_list.html              # Academy search/list table
    ├── academy_list_all.html          # Full academy dataset (~21MB)
    ├── academy_review.html            # Reviews page
    ├── charts.html                    # Dedicated charts page
    ├── detailreview1522.html          # Sample review detail
    ├── 401.html / 404.html / 500.html # Error pages
    ├── css/
    │   └── styles.css                 # Bootstrap 5.1.3 compiled stylesheet (222KB)
    ├── js/
    │   ├── scripts.js                 # Core JS: sidebar toggle, localStorage
    │   └── datatables-simple-demo.js  # Simple-DataTables initialization
    └── assets/
        ├── img/                       # Images and logos
        └── demo/                      # Chart.js demo data scripts
            ├── chart-area-demo.js     # Line chart (12-month academy growth)
            ├── chart-bar-demo.js      # Bar chart
            ├── chart-pie-demo.js      # Pie chart
            └── datatables-demo.js     # DataTables demo
```

---

## Technology Stack

### Frontend (Static HTML Application)
| Technology | Version | Source |
|---|---|---|
| HTML5 | — | Local files |
| Bootstrap | 5.1.3 | CDN |
| Chart.js | 2.8.0 | CDN |
| Simple-DataTables | latest | CDN |
| Font Awesome | 6.1.0 | CDN |
| Vanilla JavaScript | ES5/ES6 | Local files |

- **No build tool** — no Webpack, Vite, Parcel, Gulp, or npm
- **No package.json** — no Node.js dependency management
- **No TypeScript** — plain JavaScript only
- **No framework** — no React, Vue, or Angular
- All external libraries are loaded via CDN in `<head>` or before `</body>`

### Database
| Component | Details |
|---|---|
| DBMS | MySQL (schema version: 5.1.45) |
| Schema name | `buyedu` |
| DDL file | `04 .DB 테이블 명세서/buyedu_db_scheme.sql` |
| Charset | `latin1` (note: Korean content stored at application layer) |
| Storage engine | InnoDB (all tables) |

### Backend
There is **no backend source code** in this repository. The HTML files contain forms that
link to other pages but do not submit to an actual server. Any backend (API server,
session management, authentication logic) would be a separate project.

---

## Database Schema

All tables use InnoDB with unsigned INT primary keys (auto-increment) or varchar codes.
State/flag columns are consistently `varchar(1)`.

### Table Summary

| Table | Primary Key | Purpose |
|---|---|---|
| `users` | `user_no` (AI) | User accounts: email, password, name, phone, role, account_state |
| `academy` | `academy_code` (varchar 10) | Academy info: name, address, lat/lng, phone, intro |
| `edu` | `edu_code` (AI) | Classes/courses offered by an academy |
| `pick_edu` | `pick_no` (AI) | User-favourited courses (bookmarks) |
| `purchase_edu` | `purchase_uid` (varchar 100) | Course enrollment/payment records |
| `review` | `review_no` (AI) | User reviews for an academy |
| `board` | `board_no` (AI) | Community board posts (notices, Q&A, etc.) |
| `board_file` | `board_file_no` (AI) | File attachments for board posts |
| `comment` | `comment_no` (AI) | Comments on board posts |
| `recommend` | `recommend_no` (AI) | Likes/recommendations for board posts |
| `complain` | `complain_no` (AI) | Complaint/report submissions |
| `complain_reason` | `complain_reason_code` (varchar 1) | Lookup: complaint reason codes |
| `connect` | `connect_no` (AI) | User–Academy connection/relationship |

### Key Relationships
- `academy.user_no` → `users.user_no` (academy owner)
- `edu.edu_academy_code` → `academy.academy_code`
- `edu.edu_user_no` → `users.user_no`
- `review.academy_code` → `academy.academy_code`
- `board_file.board_no` → `board.board_no`
- `comment.board_no` → `board.board_no`
- `recommend.board_no` → `board.board_no`
- `complain.board_no` → `board.board_no`
- `complain.review_no` → `review.review_no`
- `complain.complain_reason_code` → `complain_reason.complain_reason_code`
- `connect.academy_code` → `academy.academy_code`
- `connect.user_no` → `users.user_no`
- `pick_edu.pick_user_no` → `users.user_no`
- `pick_edu.pick_edu_code` → `edu.edu_code`
- `purchase_edu.user_no` → `users.user_no`

---

## Code Conventions

### File Naming
- HTML pages: `snake_case.html` (e.g., `academy_list.html`, `academy_review.html`)
- CSS: single file `styles.css`
- JS: `snake_case.js` or `kebab-case-demo.js` for demo scripts

### HTML Patterns
- Bootstrap 5.1.3 grid and component classes throughout
- `form-floating` label pattern for all input fields
- Card-based layout for dashboard and forms
- Sidebar navigation with toggle (controlled via `scripts.js`)
- `lang="en"` declared on `<html>` even though content is Korean — do not change this
  without updating all pages consistently

### JavaScript Patterns
- Vanilla JS only — no jQuery, no framework
- DOM selection via `document.querySelector` and `document.getElementById`
- `localStorage` used to persist sidebar open/closed state (`sb|toggled` key)
- Event listeners attached via `addEventListener`
- Chart.js charts defined in separate `assets/demo/chart-*-demo.js` files
- Simple-DataTables initialized in `js/datatables-simple-demo.js`

### CSS Patterns
- Bootstrap 5.1.3 utility classes are the primary styling mechanism
- Semantic color classes: `bg-primary`, `bg-warning`, `bg-success`, `bg-danger`
- Custom overrides live in `css/styles.css` (do not regenerate — it is a compiled file)
- Responsive breakpoints follow Bootstrap conventions (`col-md-*`, `col-xl-*`)

### Database Conventions
- All column names: `table_prefix_column` pattern (e.g., `academy_name`, `board_title`)
- State/flag values: `varchar(1)` single-character codes
- Date columns: MySQL `date` type, named `*_date` (e.g., `review_date`, `comment_date`)
- Timestamps for account lifecycle: `in_date` (join date), `out_date` (deactivation date)
- User role stored as `varchar(10)` in `users.role`

---

## Development Workflow

### Running the Application
There is no build step. Serve the files directly from `08. 소스코드/buyedu/`:

```bash
# Using Python (quickest)
cd "08. 소스코드/buyedu"
python3 -m http.server 8080
# Open http://localhost:8080/index.html

# Using Node.js (npx)
npx serve "08. 소스코드/buyedu"
```

### Database Setup
```bash
mysql -u root -p < "04 .DB 테이블 명세서/buyedu_db_scheme.sql"
```
This creates the `buyedu` database and all tables (empty — no seed data included).

### Testing
- **No automated test suite** exists in this repository
- Manual test plans are documented in `06. 테스트계획서/`
- Test results are recorded in `07. 테스트결과서/`
- To verify UI changes, open the affected HTML file in a browser

---

## Page Reference

| URL path | Purpose |
|---|---|
| `index.html` | Login (entry point) |
| `register.html` | New user registration |
| `password.html` | Password reset/recovery |
| `main.html` | Dashboard — summary cards + monthly charts |
| `academy_list.html` | Searchable/sortable academy table |
| `academy_list_all.html` | Full data table (large file — open carefully) |
| `academy_review.html` | Academy review listing |
| `charts.html` | Standalone charts page |
| `detailreview1522.html` | Individual review detail (sample) |
| `401.html` | Unauthorized error page |
| `404.html` | Not found error page |
| `500.html` | Server error page |

---

## Important Notes for AI Assistants

1. **No backend exists here.** Do not attempt to wire up form submissions or API calls
   without first establishing that a backend service is available.

2. **No package manager.** Do not create `package.json` or run `npm install` unless the
   task explicitly requires adding a build pipeline.

3. **Korean content.** All user-facing text is in Korean. Preserve it as-is; do not
   translate or replace with English placeholders.

4. **Large file warning.** `academy_list_all.html` is ~21MB. Avoid reading it in full;
   use line-offset reads or search tools if inspection is needed.

5. **Compiled CSS.** `css/styles.css` is a compiled Bootstrap build. Append custom rules
   at the end rather than modifying Bootstrap internals within the file.

6. **CDN dependencies.** Chart.js 2.8.0 (not v3+) is used. The v2 API differs from v3.
   Keep the major version consistent when updating chart code.

7. **varchar(1) state flags.** The exact values used for state codes are not documented
   in the SQL schema — check the UI design documents (`03. 화면 설계/`) or manuals
   (`05. 매뉴얼/`) for the intended semantics before writing backend logic.

8. **Git branch:** Active development branch is `claude/claude-md-mmk90mo4n4vm3bnx-pchwq`.
   Push all changes there.
