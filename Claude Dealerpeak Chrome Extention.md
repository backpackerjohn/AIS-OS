\# Project: Orphan-Lead Follow-Up (DealerPeak)

\*\*Status:\*\* PROVEN end-to-end on page 1 (2026-06-12). Drove DealerPeak via Claude in Chrome → set the orphan recipe → searched → sorted cold-first → expanded → extracted all 100 page-1 rows via JS → applied the 3-step qualification \= \*\*56/100 qualified.\*\* Logic confirmed correct with Stephen. Next: scale to all pages \+ build the qualifier spreadsheet. (Texting is a later phase — human reviews/sends.)  
\*\*Ties to:\*\* Priority 1 (automate dealership work) \+ Priority 2 (sell 50% more cars).  
\*\*KPI:\*\* more conversations started → more trade-in opportunities → more cars. (Current response rate is poor — better \*targeting\* and a sharper \*opener\* both move this.)

\*\*Autonomy level (human-in-the-loop):\*\* The system finds and qualifies leads and drafts the text. \*\*Stephen reviews and sends.\*\* No auto-texting real customers. This is the Kill Switch.

\*\*No API.\*\* DealerPeak is web-based and has no API. We drive it through the browser (Claude in Chrome reads the page structure). The bot does the filtering, scrolling, opening, and reading that eats Stephen's time; Stephen keeps the judgment and the send.

\---

\#\# Machine A — Pick the campaign (the angle)

What to work on a given day. No fixed strategy today; just rotate so the same leads don't get hit twice in a row.

| Campaign | Trigger | Who to target | Hook |  
|---|---|---|---|  
| \*\*Incentive match\*\* | A model has strong incentives this month (e.g. Tucson / any Hyundai) | People who bought that model a few years ago | "Incentives are great right now — worth a look at trading up?" |  
| \*\*Service follow-up\*\* | Recently in for service | Recent service customers | "Did everything go okay?" → opens into trade-in talk |

\_Rule of thumb Stephen uses: "I messaged about X yesterday/last week — switch it up today. There are probably still orphans in what I worked last, but rotate."\_

\---

\#\# Machine B — Qualify the lead (is it a real orphan worth a text?)

Run this checklist on each candidate. \*\*DISQUALIFY / SKIP\*\* vs \*\*QUALIFY\*\* vs \*\*FLAG (needs Stephen's eyes)\*\*.

All the data needed is in the \*\*expanded\*\* results rows (after clicking the "+"). Qualify each lead with the 3 steps below. Reference date \= "today".

\#\#\# Results columns — what each one means  
\- \*\*Customer:\*\* name, then contact info beneath:  
  \- \*\*Eve:\*\* \= home phone → \*\*IGNORE\*\* (never counts as a usable contact).  
  \- \*\*Mobile:\*\* \= cell phone (usable).  
  \- \*\*Email:\*\* \= email (usable).  
  \- A customer may have any combination; they may have only one.  
\- \*\*Score:\*\* dealership doesn't track → \*\*ignore\*\*.  
\- \*\*Activity:\*\* the customer's last \*activity with the dealership\*. For this search: "Have Bought a Vehicle: {date}" \+ {year \+ model} \+ {salesperson who sold it}. \*\*Do NOT use this date for qualification.\*\*  
\- \*\*Last Action:\*\* the last action taken \*by someone at the dealership\* (action type \+ date). \*\*This is the date all the timing rules use.\*\*  
\- \*\*Status:\*\* \*\*ignore\*\* for this search.  
\- \*\*Working With:\*\* the salesperson the orphan lead is attached to (column is misnamed for orphans).  
\- \*\*Account / Select:\*\* ignore for now.

\#\#\# The 3-step qualification (exact, finalized)

\*\*Step 1 — Contact info.\*\* If the customer has \*\*only Eve (home phone)\*\* → \*\*FAIL\*\*. If they have \*\*Mobile and/or Email\*\* → continue.

\*\*Step 2 — Special-rep 12-month rule.\*\* This step applies \*\*only\*\* if the \*\*Working With\*\* name is one of these seven:  
\> Ackley Larry · Paul Brooke · Smittle Tyler · Middlebrooks Sammy · Paul \- HY Brooke · Diamond Timothy · Whipp Stephanie  
\- If Working With is one of those names: pass \*\*only if the Last Action date is older than 12 months\*\* (more than a year before today). If one of those names took an action within the last 12 months → \*\*FAIL\*\*.  
\- If Working With is \*\*any other name\*\* → automatically passes Step 2, continue to Step 3\.

\*\*Step 3 — 30-day rule.\*\* Using the \*\*Last Action\*\* date (NOT the Activity date):  
\- If there has been \*\*no last action within the last 30 days\*\* → \*\*PASS (qualifies)\*\*.  
\- If the last action \*\*is within 30 days of today\*\* → \*\*FAIL\*\* — \*\*unless\*\* Working With is \*\*Carroll Cierra\*\* or \*\*Miller Latoya\*\*, who \*\*pass regardless\*\*.

\#\#\# Output of qualification  
A qualifying lead is one that clears all 3 steps. For each qualifier, extract for the spreadsheet: \*\*Name, Mobile, Email, Vehicle (year/model), Selling rep, Working With, Last Action date.\*\*

\#\#\# Future refinement (not automated yet — deeper manual judgment)  
Reading each lead's \*\*History\*\* thread before texting: did they ever respond, did they say "not interested" (and how recently), did they mention negative equity (and how long ago). The 2–5-year purchase-date window already acts as a rough negative-equity guard. Layer the History read in later.

\---

\#\# DealerPeak — where orphans live \+ the filter map (recorded from the live screen)

\*\*Path:\*\* Top nav → hover \*\*Customers\*\* → \*\*Advanced Search\*\* (left of popup). URL: \`herrnsteinhyundai.dealerpeak.net/?fuseaction=CRM.Default\`.

The Advanced Search page is the orphan-hunting screen. Key controls:

\- \*\*Who (\`FilterOn\`):\*\* \`- Me \-\` (my leads) vs \*\*\`- All Customers / Entire Database \-\`\*\* ← switch to this to hunt orphans store-wide.  
\- \*\*Orphan checkbox:\*\* built-in. Check it to limit to orphan leads.  
\- \*\*Ownership checkboxes:\*\* Primary / Second / Sales / F\&I / BDC.  
\- \*\*What (\`User\_ActivityID\`) \= the campaign selector.\*\* Options include: Have Bought a Vehicle, Completed Service RO, Did Not Purchase, Generated a Lead, Have a Trade-In, Have an Expiring Lease, Own a Vehicle, Have Been In Store, Sent a Message, SMS Text, Desked a Deal, Completed a Finance Application, and more.  
\- \*\*Last / date range (\`DynamicDateRange\`):\*\* Exact Dates, week, 2 weeks, month, 2–11 months, year, 18 months, 2/3/4/5/10/20 years, Anytime. (Apply to: Due Date / Created Date.)  
\- \*\*Lead Filters:\*\* Type, N/U (classification), Online Deal, Source, Status, Open, OEM Leads.  
\- \*\*Vehicle Filters:\*\* N/U (new/used), Make, Model, Bodystyle, Fuel, VIN.  
\- \*\*Opt Out:\*\* Call / Email / Mail / SMS etc. (N/A / Yes / No) — respect these; skip anyone opted out of the channel we'd use.  
\- Buttons: \*\*Search Now\*\*, Reset. Links: Create Campaign | Work With Group.

\#\#\# GUIDE: "Previous Hyundai buyers, bought 2–5 years ago" (Stephen's standard search)

Step-by-step, exactly as Stephen runs it. This is the most common incentive-match search.

\*\*Basic Filters:\*\*  
1\. \*\*Who:\*\* select \`- All Customers / Entire Database \-\`.  
2\. \*\*Ownership:\*\* keep \*\*Primary\*\* checked (don't change).  
3\. \*\*Orphan:\*\* \*\*check\*\* the Orphan box.  
4\. \*\*What:\*\* select \*\*Have Bought a Vehicle\*\*. ⚠️ This reshuffles the columns — the middle column becomes \*\*Vehicle Filters\*\* and a \*\*Deal Filters\*\* column appears. Expected, not a bug.  
5\. \*\*Last / Dates:\*\* leave \*\*Last\*\* on \`- Exact Dates \-\`, then set the \*\*Dates\*\* window below. For "bought 2–5 years ago," set the range so nobody who bought under 2 years ago shows (e.g. 05/12/2021 → 06/11/2024 \= a 2-to-5-year window from today). Using a date window is the deliberate \*\*negative-equity guard\*\* — too-recent buyers are excluded automatically.  
6\. \*\*Everything from Search down to Score: DO NOT TOUCH.\*\*

\*\*Vehicle Filters\*\* (only two fields matter here):  
7\. \*\*Make:\*\* select \*\*Hyundai\*\*.  
8\. \*\*Model:\*\* Stephen tells me which to pick each run (any Hyundai works). Example: \*\*Elantra\*\*.

\*\*Deal Filters:\*\* leave alone.  
\*\*Opt Out:\*\* leave at N/A for the search itself, but later skip anyone opted out of the channel we'd contact them on (SMS especially).

9\. Click \*\*Search Now\*\*.

\_Note: Model list is dependent on Make — pick Make first, then Model.\_

\*\*After results load — prioritize the list:\*\*  
10\. In the \*\*\`\[ sort by: ... \]\`\*\* row above the results, click \*\*Last Action Date\*\* so its arrow points \*\*UP (▲)\*\*. By default the system sorts most-recently-contacted first; flipping to ascending puts the \*\*coldest leads (longest since anyone contacted them) at the top\*\* — that's the work-first order.  
11\. Click the \*\*"+" / "Show/Hide All"\*\* box just left of the \*\*Customer\*\* column header. This \*\*expands every row\*\* to reveal, per customer:  
    \- Phone numbers (Eve / Day / Mobile) and email  
    \- \*\*Activity line:\*\* "Have Bought a Vehicle: {date} — Vehicle: {year} {make} {model} By: {selling salesperson}"  
    \- \*\*Last Action\*\* (type \+ date) \= the freshness signal for the cold-first sort  
    \- \*\*Working With\*\* \= currently assigned salesperson  
    \- \*\*\[ Profile | History \]\*\* links per customer (History \= full contact/text thread — used for Machine B qualification)

Result columns to read: Customer · Score · Activity (vehicle \+ selling rep) · Last Action (date) · Status · Working With · Select.

\#\#\# Other campaign recipes (draft — to refine)  
\- \*\*Service follow-up:\*\* Who \= All Customers; What \= \*Completed Service RO\*; recent date range (week / 2 weeks).

\#\# Week-1 proof slice (the smallest end-to-end win)  
1\. Connect Claude in Chrome to DealerPeak.  
2\. Pick ONE campaign for today.  
3\. Apply the filter(s) together — record the exact settings here for reuse.  
4\. Walk leads until we find \*\*one\*\* that passes Machine B.  
5\. Pull its signals (name, vehicle, last contact, response history, flags).  
6\. Draft a follow-up text in Stephen's voice (\`references/voice.md\`).  
7\. Stephen reviews → sends. Done. Proof that the pipe works.  
