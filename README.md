ACP Depot Analysis Dashboard

An internal web tool for Euro Panel Products Limited (Eurobond) that turns the daily sales, finished-goods (FG) stock and sale-order Excel files into depot-wise stocking, production and transfer decisions for aluminium composite panels (ACP).

Built during a B.Tech. (AI & Data Science) On-the-Job Training at Eurobond, June–December 2026.

Features
Stock Bifurcation – upload sales + FG stock (+ optional sale-order file); get one Excel workbook with ABC class, MOQ, saleable vs ageing stock and depot-to-depot transfer suggestions.
FG Stock File Builder – builds the stock file from a raw multi-sheet workbook, fills missing manufacturing dates from the batch code, merges in-transit rows.
Warehouse Summary & Depo MOQ, Production to BE, Stock Status Dashboard, Production Dashboard, Open Sale Orders, Grade Shuffling, Coil MOQ – all derived from the same upload, no extra files.
Reference data – FG, Coil and Paint masters, MOQ Master, Coil Conversion Factors (search, edit, bulk upload).
30-day history of every run, kept automatically.
Login and access control – per-module No access / View / Edit, optional expiry, forced password change, lockout, activity log.
Calculation logic
Step	Rule
ABC class (per depot)	Items ranked by sales area; cumulative share ≤30% = A+, ≤60% = A, ≤80% = B, else C
MOQ (sqm)	Average monthly sqm × cover multiplier (A+ 2, A 1.5, B 1, C 0.5)
MOQ (sheets)	⌈MOQ sqm ÷ (Length × Width ÷ 1,000,000)⌉
Ageing	Today − manufacturing date > 730 days (changeable on the page)
Production required	(MOQ + (SO qty − allocated)) − UMG stock excluding Aging and Block
Transfers	Excess stock matched to nearest depots by great-circle distance

Depot code variants (PUN→PUNE, BHI→BHW, NAG→NGP) are mapped automatically.

Tech stack

Node.js 22, Express 5, Multer, SheetJS (xlsx), dotenv; Chart.js (CDN) in the browser. No database – everything is stored as files under data/.

Run locally
bash
git clone <this-repo-url>
cd <repo>
npm install
npm start

Open http://localhost:3000. On first run the site asks you to create the administrator account.

Optional: copy .env.example to .env and set ADMIN_USERNAME / ADMIN_PASSWORD to create the first admin automatically (quote values containing #).

Variable	Purpose	Default
PORT	Server port	3000
APP_TIMEZONE	Time zone for display	Asia/Kolkata
ALLOWED_HOSTS	Extra hostnames allowed to post forms	–
Project structure
server.js              routes, pages, uploads
lib/stockAnalysis.js   analysis engine
lib/fgFileBuilder.js   raw workbook -> FG stock file
lib/historyManager.js  30-day snapshots
lib/auth.js, authRoutes.js   login, users, access, audit log
lib/masterData.js, moqMaster.js, coilConversion.js   reference data
public/                logos
data/                  runtime files (git-ignored)
Deployment

Runs on any Node.js host (tested on Hostinger Node.js Web App, framework preset Express, Node 22). Keep the data/ folder between updates – it holds users, master data and history. Serve over HTTPS.

Security notes

Passwords are scrypt-hashed; sessions are stored hashed (12 h, or 30 days with "keep me signed in"); 5 failed logins lock an account for 15 minutes; cross-site form posts are refused. The xlsx 0.18.5 package has known advisories, so accept uploads only from trusted users.

Confidentiality

This repository contains no company data. Upload files, master data and accounts stay in the git-ignored data/ folder.

Author

Jenish B. Soni – B.Tech. AI & Data Science, DJSCE, University of Mumbai
