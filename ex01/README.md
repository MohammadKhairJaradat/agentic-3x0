# Exercise 01 — Reading the Room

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
