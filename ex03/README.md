# Exercise 03 — Three Clients, No Excuses

## Data vs Invention

**Test A — no data, generic prompt:**
```text
Subject: Streamline Your Healthcare Operations

Hi there,

I hope this email finds you well. At our software company, we help healthcare organizations improve efficiency, reduce administrative costs, and enhance patient satisfaction through our innovative digital platform.

Many hospitals and clinics like yours struggle with outdated workflows and scattered data. Our customers typically save hours every week and see measurable ROI within the first 90 days.

Would you be open to a quick 15-minute call next week to see how we can help your team grow?

Best regards,
Alex
```

**Test B — with real data:**
```text
Subject: Centralizing patient records ahead of MediCare Solutions' Q3 audit

Hi Sophie,

I saw that MediCare Solutions supports a team of 120 employees while still managing patient records across Excel and paper files. Without a centralized patient data system, that heavy manual workload gets even harder to handle with a Q3 audit approaching.

Our software helps teams move patient data into one organized place so your operations stay clear and ready to review.

Would you be open to a brief 15-minute conversation next week to see if it could help before Q3?

Best regards,
Alex
```

---

## Reading the Room

**Step 2 result WITHOUT the system prompt:**
```text
Hi Sophie,
With 120 employees at MediCare Solutions still juggling Excel and paper records, prepping for your Q3 audit and HIPAA compliance must be exhausting.
Our platform helps healthcare teams cut audit prep time in half with automated workflows.
Happy to show you a quick demo before your deadline hits.
Are you free for 15 minutes this Tuesday?
```
*(Note: "HIPAA compliance" and "cut audit prep time in half" were invented—neither appears in `clients.txt`.)*

**Step 2 result WITH the system prompt:**
```text
Hi Sophie,
I noticed MediCare Solutions is managing patient records with Excel and paper across a 120-employee team.
Without a centralized patient data system, that manual workload adds pressure ahead of your Q3 audit.
If you are still evaluating options before Q3, I would love to share how we can help centralize those records.
Would you be open to a short 15-minute call next week to talk through your needs?
```
*(Note: Every single detail traces back to `clients.txt`—zero invented compliance rules or stats.)*

---

## First Email

**`SYSTEM_PROMPT` used in `outreach.py`:**
```text
You are a sales representative at a software company writing short, personalized outreach emails.

Rules:
- Never invent, assume, or extrapolate any information about a client, their company, their past decisions, or your own product's metrics.
- Only use facts explicitly stated in the provided client profile.
- Address the contact directly by name. If the contact name or profile fields are missing or marked unknown, use a polite general greeting and naturally acknowledge that you do not have their current details yet instead of guessing.
- Reference at least 2 specific details from the profile whenever they are provided.
- Keep each email concise: 5 to 8 lines maximum, plain text only (no Markdown symbols like # or **).
- End with one clear, low-friction call to action.
- Do not add commentary or notes outside the email itself.
```

**`USER_PROMPT_TEMPLATE` used in `outreach.py`:**
```text
Here is the client profile:

{client_profile}

Write a personalized outreach email for this client.
Reference at least 2 specific details from the profile when available, and do not invent anything that is not listed above.
```

---

## Three Clients No Excuses

**Which client was hardest to write for and why:**
Client 3 (every field marked `unknown` in `clients.txt`) was the hardest because the AI had zero real details—no name, no company, no industry, and no pain point—yet still had to write a polite, short outreach email without hallucinating anything. Client 2 (Marcus Osei at BuildRight Construction) was the second trickiest because the note mentions he evaluated 2 competitors last year and did not buy for unknown reasons, so the prompt had to stop the AI from guessing why he passed.

**System prompt addition used to handle outdated data:**
```text
Additional rule for data currency:
- The CRM details we have on file may be slightly outdated (roles, current tools, or priorities can change).
- Weave a brief, natural check-in into the email asking whether those details still match their current role or focus — for example, "if that is still your focus" or "let me know if your setup has changed since our last note."
- Never write it as an apology, a caveat, or a legal disclaimer (avoid phrases like "sorry if this is outdated" or "disclaimer: our records may not be current").
```

**How `outreach.py` was modified for Exercise 03:**
I updated `HTML_TEMPLATE` to hold two separate placeholders (`<!-- CLIENT_EMAILS_ORIGINAL -->` and `<!-- CLIENT_EMAILS_UPDATED -->`) in a side-by-side grid, updated `generate_html()` to accept a target placeholder plus a `reset` flag, looped through all 3 profiles in `clients.txt` for both `SYSTEM_PROMPT` and `SYSTEM_PROMPT_UPDATED` (6 API calls total), and made two `generate_html()` calls so both versions appear side by side in `index.html`.
