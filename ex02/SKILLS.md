# SKILLS.md — Sales

## Data vs Invention

**Which specific details appeared in Test B, and why it is more effective (3 sentences):**
Test B referenced MediCare Solutions, Sophie Nguyen's role as Operations Manager, the 120-employee team size, their current reliance on Excel and paper-based patient records, the lack of a centralized system, and the upcoming Q3 audit. Because those exact operational details appear right in the opening lines, the email reads like real homework instead of a mass-mailed pitch. A busy prospect is far more likely to reply when the message names the exact problem they are trying to solve before their actual deadline.

**What would happen without "Do not invent" (1 sentence):**
Without that constraint, the AI would fill in made-up details like fake compliance claims, invented savings percentages, or imaginary software features that could immediately break trust with the prospect.

---

## Reading the Room

**What changed, and why "do not invent" matters in sales (2 sentences):**
Even when given the real profile, running Step 2 without a system prompt let small unverified extras slip in (like assuming HIPAA compliance prep and promising a cut in audit time), while adding the system prompt stripped everything down to facts explicitly present in the profile. In sales, one wrong assumption or made-up claim kills credibility immediately—prospects notice straight away when you guess wrong about their business.

---

## First Email

**What the email would look like without the client data (2 sentences):**
Without passing `clients.txt` into `{client_profile}`, the AI would fall back to a generic cold-email template filled with vague buzzwords ("streamline operations", "save time", "measurable ROI") and no recipient name or real problem. Even with a strict system prompt, the email would have nothing specific to reference and would either refuse to fill the gaps or look indistinguishable from spam.
