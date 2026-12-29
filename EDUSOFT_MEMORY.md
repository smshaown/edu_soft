# EduSoft QuickChat Memory (`edusoft.quickchat.bd`)

## Scope
- Ei folder sudhu **EduSoft Service** (`edusoft.quickchat.bd` / `edusoftservice.com`) education management software communication & AI/Auto-Reply management-er jonno.
- Never send messages directly from `/admin/chat` unless user explicitly asks. Default: draft Bangla reply text so user can review & send.
- Never store login passwords in this file.

## Business Facts (Verified from QuickChat)
- **Brand:** Edusoft Service (Mohasagor IT Solutions)
- **Address:** House-08 (5th floor), Block-A, Road-07, Mirpur-10, Dhaka-1216
- **Support Phone / WhatsApp:** `01635289430` (`8801635289430`)
- **Email:** `info@edusoftservice.com`
- **Institution types:** স্কুল, কিন্ডারগার্টেন, কলেজ, মাদ্রাসা (আলিয়া/দাখিল/আলিম/কওমি/হিফজ/নূরানী), কোচিং সেন্টার ও মাল্টি-ব্রাঞ্চ।
- **Free Demo / Trial:** **১৪ দিন** (14-day free demo — 2026-12-27 ager moto revert kora hoyeche).
- **Pricing (sudhu customer chaile bolte hobe):**
  - Free: `৳০`
  - Standard: `৳১০/শিক্ষার্থী/মাস` + এককালীন সেটআপ ফি `৳৫,০০০`
  - Ultimate: `৳১০/শিক্ষার্থী/মাস` + এককালীন সেটআপ ফি `৳১০,০০০`
  - SMS: ২০+ রিচার্জে `৳০.৫/SMS` (মেয়াদ ৩৬৫ দিন)
- **Key features:** Student/Admission, Class/Section/Routine, Digital Attendance (৬ উপায়: Manual, QR/Barcode, Face Scan, Face Enrollment, Fingerprint/RFID/ZKTeco), Fees/Accounts (bKash/Nagad/SSLCommerz/aamarPay), Exam/GPA/Result, Teacher/Staff Payroll, Auto SMS, Free Data Migration (২৪–৪৮ ঘণ্টা), Free Live Training, Custom Domain/SSL।
- **Links:**
  - Website: `https://edusoftservice.com`
  - Pricing: `https://edusoftservice.com/pricing`
  - Features: `https://edusoftservice.com/features`
  - School Demo: `https://school.edusoftservice.com`
  - Madrasah Demo: `https://madrasah.edusoftservice.com`
  - Free Trial / Register: `https://edusoftservice.com/register`
  - Tutorials: `https://edusoftservice.com/tutorials`

## Communication / Brand Voice Rules
1. **No color / size / delivery / physical product orders** — eta education software service.
2. **Price rule:** Customer nije dam/cost/package na chaile age theke price bolbe na.
3. **No assumptions:** Customer sudhu "স্কুল" bolle "হাই স্কুল" dhorbe na. Institution type & student count clear na thakle politely jiggesh korbe.
4. **Dynamic student count:** Hardcode na kore customer-er dewa number onujayi relevant benefit bolbe.
5. **No re-asking:** Customer already name/location/student count/number dile abar chaibe na.
6. **Tone:** Sohoj, natural, concise Bangla. `"স্যার/ম্যাম/ভাই/আপু"` bad diye `"আপনি"` use korbe.
7. **Demo CTA:** 11-digit mobile/WhatsApp number + institution name pele demo confirm.

## QuickChat Admin Status (Verified 2026-12-27)
- **URL:** `https://edusoft.quickchat.bd/admin` (Login: `shibbirahmad920229@gmail.com`)

## System Admin Panel (Verified 2026-12-29)
- **URL:** `https://edusoftservice.com/system/login` (Email: `admin@edusoft.bd` — password NOT stored in memory for security)
- **Tenants List:** `/system/tenants` (22 entries)
- **School Demo Tenant (`school.edusoftservice.com`):** `/system/tenant/21229283-5a23-4b40-9098-134c38b29e9b/details` → button `Login to Dashboard` opens `https://school.edusoftservice.com/admin/dashboard`
- **Live Students Menu (9 routes verified 2026-12-29):**
  - `Add Student`: `/admin/student/add`
  - `Student List`: `/admin/student` (Search by ID/Name/Phone/Father's Name, Filter, Sort A→Z, Export, Refresh)
  - `Student Payment / Dues`: `/admin/student/due/list` (Class-wise Due Breakdown, Monthly Collection Trend 6 Months, All Time, Filter, Sort A→Z, Export, Add Student Payment, SMS button)
  - `Attendance List`: `/admin/student/attendance` (Class View, Student View, Export PDF, All Time, Filter, Sort A→Z)
  - `Manual Attendance`: `/admin/store/student/attendance` (Class*, Shift, Section, Month*, Load sheet + Scan cards shortcut)
  - `ID Card Scan`: `/admin/attendance/scan` (Camera QR/ID scan + Card number reader/manual input, instant Present)
  - `Face Scan`: `/admin/attendance/face-scan` (Camera face scan, instant Present)
  - `Face Enrollment`: `/admin/attendance/face-enrollment` (Students / Teachers & staff tabs, Class*/Shift/Section, 3–5 photos/person; needs Face scan ON in Attendance Settings)
  - `Fingerprint`: `/admin/attendance/fingerprint` (Enroll with Student ID / Staff ID; pulls punches every 5 mins; first punch = Present, last punch = Out time when Out time ON in Attendance Settings)
- **Live Teachers & Staff Menu (10 routes verified 2026-12-29):**
  - `Add Staff`: `/admin/team/member/add` (Position: Top Management/Teacher/Office Staff, Monthly Basic Salary → auto salary slip on 1st of month, Resume/CV & Photo 300×300)
  - `Staff List`: `/admin/team/member` (Search, All Time, Filter, Sort A→Z)
  - `Attendance List`: `/admin/team/attendance/report`
  - `Manual`: `/admin/team/attendance`
  - `ID Card Scan`: `/admin/team/attendance/scan`
  - `Face Scan`: `/admin/team/attendance/face-scan`
  - `Face Enrollment`: `/admin/team/attendance/face-enrollment`
  - `Fingerprint`: `/admin/team/attendance/fingerprint`
  - `Leave Requests`: `/admin/team/leave-requests` (Search by teacher name/Staff ID, Filter, Leave Types)
  - `Class Diary`: `/admin/team/class-diary` (Read-only: taught today, next topic, tasks & files; filter From/To, Class, Subject, Teacher)
- **Live Academic Menu (8 routes verified 2026-12-29):**
  - `Class Management`: `/admin/class` (Class Name, Class Teacher, Shifts/Sections, Assigned Subjects, Status, Search, Filter, Add Class)
  - `Shifts`: `/admin/shift`
  - `Sections`: `/admin/section`
  - `Routine`: `/admin/class-routine` (Day, Period, Subject, Teacher; publishes to `/routine`)
  - `Subjects List`: `/admin/subject`
  - `Assign to Class`: `/admin/subject/assign`
  - `Academic Calendar`: `/admin/academic/calendar` (Google Calendar Embed Code pasted in Site Settings)
  - `Academic Year`: `/admin/academic/year`
- **Live Examination Menu (4 routes verified 2026-12-29):**
  - `Exams`: `/admin/exam` (Exam Name, Exam Type, Academic Year, Status, Search, Filter, Add Exam; demo has Pre-Test, Test Exam, Annual, Half-Yearly, Mid Term)
  - `Routine`: `/admin/exam-routine` (`Add Exam Routine` → `/admin/exam-routine/add`, All Time, Filter)
  - `Result`: `/admin/exam-result` (`Enter Results`, search by exam/class/section/shift, Filter, Sort A→Z, auto GPA & Pass Rate)
  - `Grades`: `/admin/grade` (`Add More`, `Save All`, custom GPA grade ranges — never overlap)
- **Live Accounts Menu (6 routes verified 2026-12-29):**
  - `Credit`: `/admin/credit`
  - `Debit`: `/admin/debit`
  - `Fund Transfer`: `/admin/fund/transfer`
  - `Bill Statement`: `/admin/bill/statement`
  - `Balance`: `/admin/balance`
  - `Credit/Debit Purpose`: `/admin/account/purpose`
- **Live Inventory Menu (5 routes verified 2026-12-29):**
  - `Products`: `/admin/products/1`
  - `Purchase`: `/admin/purchase/all`
  - `Sale`: `/admin/sale/office`
  - `Supplier`: `/admin/supplier`
  - `Due`: `/admin/credit/due`
- **Live Reports Menu (3 routes verified 2026-12-29):**
  - `Daily Report`: `/admin/account/daily/report`
  - `Profit Report`: `/admin/profit/report`
  - `Accounts Report`: `/admin/accounts/monthly/report`
- **Live Notice Board Menu (2 routes verified 2026-12-29):**
  - `Notice List`: `/admin/notices`
  - `News & Events`: `/admin/news-and-events`
- **Live Institute Management Menu (3 routes verified 2026-12-29):**
  - `Director List`: `/admin/director`
  - `Loan`: `/admin/loan/manage`
  - `Investment`: `/admin/company/investment`
- **Live Website Setup Menu (8 routes verified 2026-12-29):**
  - `Slider`: `/admin/slider`
  - `Gallery`: `/admin/gallery`
  - `Video Gallery`: `/admin/video-gallery`
  - `Activities`: `/admin/activities`
  - `Blog & News`: `/admin/blog-posts`
  - `Institute Features`: `/admin/institute-features`
  - `Site Setup`: `/admin/general/setting` (5 tabs: Info/EIIN/Top Bar, Branding, Social & Embeds, SEO, FAQ)
  - `About Page`: `/admin/about-page`
- **AI Settings (`/admin/ai/settings`):**
  - `Business type`: `Service business`
  - `Instant price reply` (BN/EN): Updated to EduSoft-only (no `{colors}`, `{sizes}`, `{name}`, `{price}`, `{offer}`).
  - `Business brief -> Brand voice`: Rule **৬)** forbidding color/size/delivery/physical order; Rule **৭)** (`2026-12-28`, `Settings saved.`) forbidding repeating `register` link if already sent, and when customer shares/corrects student count, never volunteer price — ask only for mobile/WhatsApp number. Total `1449 / 1500` chars.
  - `Answer order status questions`: `Off`
  - `Out-of-stock products`: `Don't mention`
  - Note: `EduSoft Service` account `Messages` AI toggle turned **`On`** (`2026-12-28`); `Comments` AI toggle remains `Off`.
  - `When AI isn't sure` & `When a person is needed` (BN/EN): Removed `"স্যার"` / `"Sir"` (`AI reply settings saved.`).
- **AI Knowledge (`/admin/ai/knowledge`):** 86 active Q&As (clean — 0 color/size/product/delivery).
- **Auto Reply Rules (`/admin/auto-reply/rules`):** 20 rules (17 active, 3 paused).
  - Fixed Rule `#4 How to Register & Start` (`2026-12-28`): Removed broad single-word `রেজিস্ট্রেশন`, added `রেজিস্ট্রেশন করতে চাই` & `রেজিস্ট্রেশন করবো` (`Auto reply saved.`).
  - Added Rule `#20 Registration Completed` (`2026-12-28`): Keywords (`রেজিস্ট্রেশন করলাম`, `রেজিস্ট্রেশন করেছি`, `রেজিস্ট্রেশন সম্পন্ন`, `রেজিস্ট্রেশন শেষ`, `registration korlam`, `registration korechi`, `registration done`, `registered`) with short BN/EN thank-you reply (`Auto reply created.`).
  - Fixed Rule `#7 School Management Software`: `হাই স্কুলের জন্য` → `স্কুলের জন্য` & removed static `"আপনার স্কুলে মোট শিক্ষার্থী কতজন?"` re-ask (`Auto reply saved.`).
  - Fixed Rule `#10 Contact Number & Support` (`2026-12-28`): Removed broad whole-word keywords (`phone`, `phone number`, `contact`, `contact number`, `mobile number`, `whatsapp`, `whatsapp number`, `whatsapp no`, `num`, `ফোন নাম্বার`, `নাম্বার`, `মোবাইল নাম্বার`, `যোগাযোগ`, `হোয়াটসঅ্যাপ`). Kept 9 request-only keywords (`contact info`, `number den`, `number din`, `helpline`, `নাম্বার দেন`, `নম্বর দিন`, `সাপোর্ট`, `support`, `নাম্বার দিন`). Updated BN/EN reply text so it thanks if number already shared instead of re-asking (`Auto reply saved.`).
- **Attributes (`/admin/inventory/attributes`):** Empty (`No attributes found.`).
- **Products (`/admin/products/1`):** 2 sample non-variant products remain (`CODE: 1000` `EDU-SCH-STD`, `CODE: 1001` `EDU-MAD-STD`). UI has NO Delete/Archive button — must ask QuickChat support to remove from backend.
- **Platform limitation:** QuickChat default UI placeholders/banners (`কালার`, `সাইজ`, `Product`, `১টি অ্যাডে এখনো প্রোডাক্ট যোগ করা হয়নি`) come from platform code and cannot be removed from admin UI.

## Lead Reply Log (2026-12-27)
- **Md Jasim Uddin** (`04:40`, `New Sales Ad Edu 14.12.26`): Said `৬ষ্ঠ থেকে ১০ম` → suggested reply drafted (no auto-send).
- **Md Tawhidul Hoque** (`00:21`, `New Sales Ad Edu 14.12.26`): Asked demo (auto-replied), then `সফটওয়্যারটি আমার শিক্ষা প্রতিষ্ঠানের জন্য উপযুক্ত?` → suggested reply drafted.
- **Johurul Islam** (`21:41`, `New Sales Ad Edu 14.12.26`): Gave `আইডিয়াল টিচিং হোম নবাবগঞ্জ, দিনাজপুর শিক্ষার্থী ১৯২ জন` → suggested reply asking only for 11-digit mobile/WhatsApp number.
- **মোঃ কাউছার রহমান ভূঁইয়া** (`Screenshot_35.png`): Said `আমার স্কুল দরকার` → old Rule `#7` wrongly said `হাই স্কুলের` (now fixed). Later gave `১৭৮ জন স্টুডেন্ট` & `০১৬৩৫২৮৯৪৩০` (EduSoft's own support number — likely test/mistake).
- **Awlad Hossain** (`2026-12-28`, `New Sales Ad Edu 14.12.26`, Stage: `Qualified`): Sent `School.Student number:130.` → Rule `#7` replied. Then sent `Joslong S.R Oxford School. Phone no.01924748145` → old Rule `#10` falsely triggered on `phone` and re-asked for number (now fixed). Then sent `01924748145`. QuickChat auto-saved `Phone: 8801924748145`. Dynamic draft reply provided (no auto-send).
- **দুর্গম পথ** (`2026-12-28`, `New Sales Ad Edu 14.12.26`, Stage: `Qualified`): Sent `প্রতিষ্ঠানের নাম নব প্রতিষ্ঠিত কোরানিক ইন্টারন্যাশনাল একাডেমি।` & `ফ্রিতে ডেমো পাওয়া যাবে?` → Rule `#3` replied. Team replied at `10:01`. Sent `01711581611` at `11:59` → AI Reply thanked dynamically (worked). Sent `রেজিস্ট্রেশন করলাম` at `12:02` → old Rule `#4` falsely matched `রেজিস্ট্রেশন` and sent register link again (now fixed via Rule `#4` + new Rule `#20 Registration Completed`). Phone auto-saved: `8801711581611`.
- **Md. Aminul Islam** (`2026-12-28`, `New Sales Ad Edu 14.12.26`, Stage: `Contacted`): Sent `demo` on `27 Dec 23:21` → Rule `#3` sent register link (seen, no reply). Draft follow-ups provided (no auto-send).
- **মাদরাসাতুল মুবারক আল ইসলামিয়া** (`2026-12-28`, `New Sales Ad Edu 14.12.26`, Stage: `Interested`): Sent Madrasah demo details (`106`), Rule `#3` sent register link. Corrected to `১৬০ জন ছাত্র` → AI Reply wrongly volunteered `১০ টাকা/মাস` price, repeated register link, and didn't ask mobile number (fixed via Brand voice Rule **৭)**). Draft reply provided (no auto-send).

## Full Inbox Audit Log (2026-12-29 — Top 25 Chats Read, No Messages Sent)
- **QuickChat Admin:** `https://edusoft.quickchat.bd/admin/login` (Email: `shibbirahmad920229@gmail.com` — password NOT stored in memory for security).
- **Qualified — Priority Call/Follow-up:**
  - **MD Rahmot** (`8801759389444`, Dec 29 08:53, NO call/tag yet): **সুজাপুর রহমানিয়া নুরানি কিন্ডারগার্টেন মাদ্রাসা**.
  - **রেজওয়ানুল হক** (`8801304091732`, Dec 28 20:18, NO call/tag yet): School, **450 students**, asked teacher access + monthly/yearly price.
  - **ফিরে এসো আল্লাহর পথে** (`8801637836674`, Dec 26/28, NO tag): **দারুল উলুম তাহেরিয়া নূরানী হাফিজিয়া মাদ্রাসা** (asked auto-call → AI said SMS only; asked price in writing).
  - **মাদরাসাতুল মুবারক আল ইসলামিয়া** (`8801970506027`, Unreplied, Tag: `কল দিয়েছি রিসিভ করে নাই`): 160 students.
  - **Awlad Hossain** (`8801924748145`, Unreplied, Tag: `কল দিয়েছি রিসিভ করে নাই`): Joslong S.R Oxford School, 130 students.
  - **দুর্গম পথ** (`8801711581611`, Tag: `কথা হয়েছে একাউন্ট এক্টিভ দেখে জানাবে`, Notes: call again **Jan 2, 2027**).
- **Warm (Missing Phone / Special):**
  - **Md Asadul Islam** (Dec 28 19:43): School, 90–100 students (needs phone + name).
  - **Hasan Mahmud Arif** (Tag: `done`, Note: `একাউন্ট ক্রিয়েট করেছে কথা বলা হৈছে`).
  - **Sheikh Rasel** (Dec 27 17:39): Kindergarten ~120 students (also asked FB boost).
  - **উম্মে নিসয়ান নিসা** (Dec 27 14:48): Qawmi Madrasah (manual reply wrongly said `৯০ দিন (৩ মাস) ফ্রি` instead of `১৪ দিন`).
- **QuickChat AI Upgrade (2026-12-29):**
  - Updated per-account **`Brief for EduSoft Service`** (`Brief saved.` — previously empty `0/1500`) with full verified knowledge from all 10 live Admin Dashboard modules + humanization/anti-repetition rules (1–3 warm Bangla sentences, `"আপনি"` only, max 1 soft question, never re-ask shared info, mirror student count/name, never repeat `register` link, strictly **14-day** free demo, always state BOTH monthly `৳১০/ছাত্র/মাস` + setup `৳৫,০০০/৳১০,০০০` when asked, NO auto-call, honest guardrails on Hifz/domain/device/masking SMS).
  - Updated **`Pause after a team reply`**: `60 min` → **`120 min`** (`AI reply settings saved.`).
  - Paused **6 broad hijacking Auto Reply rules** (`11 Active, 9 Paused` — `Auto reply turned off.`) so AI handles multi-turn context properly:
    - `#6 Madrasah Management Software` (was re-asking name/phone after client already shared them)
    - `#7 School Management Software` (was interrupting mid-chat on `স্কুল`)
    - `SMS Service & Pricing` (was hijacking auto-call questions with SMS rate card)
    - `Core Features & Modules` (hijacked `S M Shaown` at `13:19` and re-asked institution type after `Faridabad High School, Shampur`)
    - `Edusoft Services Overview` (blindly re-asked type & student count)
    - `Pricing & Packages` (blindly re-asked type & student count)
  - **Rule `#3 Free Trial & Live Demo`** (BN & EN) restored to full polite text per user request (2026-12-29): `"জি, অবশ্যই! আমাদের সফটওয়্যারে ১৪ দিনের ফ্রি ডেমো সুবিধা রয়েছে। আপনি চাইলে নিচের লিংক থেকে নিজেই রেজিস্ট্রেশন করে ডেমো ব্যবহার শুরু করতে পারেন: https://edusoftservice.com/register অথবা আপনার প্রতিষ্ঠানের নাম ও মোবাইল নম্বরটি শেয়ার করতে পারেন। আমাদের টিম আপনাকে ডেমো অ্যাকাউন্ট তৈরি করতে সহযোগিতা করবে।"`
  - AI Knowledge (`94 active, 1 off`): Turned **Off** the duplicate short `ফ্রিতে ডেমো পাওয়া যাবে?` Q&A so both Auto Reply & AI Reply use the exact same full polite text.
  - Fixed **`M. Mahbubul Alam`** mistakes live in AI Knowledge (2026-12-29):
    - Taught exact formatted answer for mobile + detailed price (`Free ৳০` + `Standard ৳১০/ছাত্র/মাস + ৳৫,০০০` + `Ultimate + ৳১০,০০০ (Staff Payroll)` + `SMS ৳০.৫` + `১৪ দিন ফ্রি ট্রায়াল`, zero pushy phone ask).
    - Added `"ধন্যবাদ / Thanks"` Q&A so AI replies politely without pushing for name/phone.
  - Added **5 new AI Knowledge Q&As** (`86 → 91 active`): Auto call vs SMS, Monthly/Yearly payment, Teacher access/RBAC, Madrasah residential/non-residential/day-care (honest Hifz note), Facebook boost off-topic clarification.
  - Added **10 Saved Replies** (`/admin/chat/saved-replies`, type `/` in Inbox chat box): `/callmissed`, `/demohelp`, `/madrasah`, `/bigschool`, `/price`, `/demo`, `/regdone`, `/phone`, `/inactive`, `/location`.

## Generated Files Index (2026-12-29)

### Root (`C:\Users\MIT\Desktop\new_file\`)
- `Edusoft_Call_Center_Practice_Script.md` — Practice call script, 6 short features, 4 differentiators, pricing, objection handling, Cheat Sheet & links (includes `সারসংক্ষেপ`).
- `Edusoft_Call_Center_Practice_Script.docx` — First `.docx` version of call center practice script.
- `Edusoft_Call_Center_Practice_Script_v2.docx` — Updated `.docx` version with `সারসংক্ষেপ (এক নজরে পুরো বিষয়টি)`.
- *(Reference originals)* `Edusoft_Client_Support_Training_Guide.docx`, `School_Management_Admin_Training.pptx`, `School_Management_Admin_User_Guide.docx`, `Screenshot_35.png`.

### Admin Dashboard (`C:\Users\MIT\Desktop\new_file\Admin Dashboard\`) — 15 files
- **Master Guides & Scripts:**
  - `Edusoft_All_Modules_Summary.docx` — All 10 modules' `মূল বক্তব্য (সারাংশ)` cards + 5 short Client Q&A cards + 4-group 2–3 min explanation flow.
  - `Edusoft_A_to_Z_Expert_Call_Script.docx` — Full no-question A-to-Z expert call-center pitch covering every module, 6 reasons to choose Edusoft, pricing, closing & memory formula.
  - `Edusoft_Inactive_Client_Followup_Guide.docx` — Phone & WhatsApp follow-up guide for clients who took a website/account but haven't added data or used it yet.
- **Module Live Cheat Sheets (each has `মূল বক্তব্য`, feature table, short script, 3 quick points):**
  - `Edusoft_Students_Live_Cheat_Sheet.docx` (9 live routes)
  - `Edusoft_Students_Module_Call_Guide.docx` (detailed Students call guide)
  - `Edusoft_Students_Short_Summary.md` (text summary + 9 one-liner features)
  - `Edusoft_Teachers_Staff_Live_Cheat_Sheet.docx` (10 live routes, incl. `Class Diary` & auto salary slip)
  - `Edusoft_Academic_Live_Cheat_Sheet.docx` (8 live routes, incl. Google Calendar Embed)
  - `Edusoft_Examination_Live_Cheat_Sheet.docx` (4 live routes)
  - `Edusoft_Accounts_Live_Cheat_Sheet.docx` (6 live routes)
  - `Edusoft_Inventory_Live_Cheat_Sheet.docx` (5 live routes)
  - `Edusoft_Reports_Live_Cheat_Sheet.docx` (3 live routes)
  - `Edusoft_Notice_Board_Live_Cheat_Sheet.docx` (2 live routes)
  - `Edusoft_Institute_Management_Live_Cheat_Sheet.docx` (3 live routes)
  - `Edusoft_Website_Setup_Live_Cheat_Sheet.docx` (8 live routes)
