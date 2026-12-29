# Edusoft Service — Support, Training & Admin Dashboard Guides

Documentation, call-center scripts, live cheat sheets, and training materials for **Edusoft Service** (`edusoftservice.com`).

## Repository Structure

### Root Files
- `EDUSOFT_MEMORY.md` — Verified QuickChat, System Admin, and module route notes
- `Edusoft_Call_Center_Practice_Script.md` — Call-center practice script and quick guide (Markdown)
- `Edusoft_Call_Center_Practice_Script.docx` — Call-center practice script (DOCX)
- `Edusoft_Call_Center_Practice_Script_v2.docx` — Updated call-center practice script (DOCX)
- `Edusoft_Client_Support_Training_Guide.docx` — Client support training guide
- `School_Management_Admin_Training.pptx` — School management admin training presentation
- `School_Management_Admin_User_Guide.docx` — School management admin user guide
- `Screenshot_35.png` — Reference screenshot

### `Admin Dashboard/`
- `Edusoft_A_to_Z_Expert_Call_Script.docx` — Full A-to-Z expert call script
- `Edusoft_All_Modules_Summary.docx` — All modules summary
- `Edusoft_Inactive_Client_Followup_Guide.docx` — Inactive client follow-up guide
- `Edusoft_Students_Module_Call_Guide.docx` — Students module call guide
- `Edusoft_Students_Short_Summary.md` — Students module short feature summary
- `Edusoft_Academic_Live_Cheat_Sheet.docx` — Academic module live cheat sheet
- `Edusoft_Accounts_Live_Cheat_Sheet.docx` — Accounts module live cheat sheet
- `Edusoft_Examination_Live_Cheat_Sheet.docx` — Examination module live cheat sheet
- `Edusoft_Institute_Management_Live_Cheat_Sheet.docx` — Institute Management live cheat sheet
- `Edusoft_Inventory_Live_Cheat_Sheet.docx` — Inventory module live cheat sheet
- `Edusoft_Notice_Board_Live_Cheat_Sheet.docx` — Notice Board live cheat sheet
- `Edusoft_Reports_Live_Cheat_Sheet.docx` — Reports live cheat sheet
- `Edusoft_Students_Live_Cheat_Sheet.docx` — Students module live cheat sheet
- `Edusoft_Teachers_Staff_Live_Cheat_Sheet.docx` — Teachers & Staff live cheat sheet
- `Edusoft_Website_Setup_Live_Cheat_Sheet.docx` — Website Setup live cheat sheet

## Notes
- Temporary Playwright MCP logs/snapshots (`.playwright-mcp/`) and Office lock files are excluded via `.gitignore`.
- Never commit passwords, tokens, or private client credentials.

## Publishing to GitHub (When Ready)
1. Create a new repository on GitHub (recommended: **Private** because this repo contains internal scripts and admin route notes).
2. Run:
   ```powershell
   git add .
   git commit -m "Initial commit: Edusoft support and admin guides"
   git remote add origin https://github.com/smshaown/<REPO_NAME>.git
   git push -u origin main
   ```
