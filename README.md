# Git Insecurities Lab v2(a.k.a. “Your Repo Is Not Source of Truth")

> A professionally funny, academically grumpy follow-up to my security research lectures from ~a decade ago:
> **Git is a fantastic tool for collaboration. It is not a truth oracle.**

This repository is an **educational lab** that demonstrates **modern, real-world insecurities and footguns** in Git-centric workflows—especially the ones that quietly power “productivity dashboards,” compliance narratives, and bonus cycles.

If your organization treats `git log` like a notarized affidavit, this project is your intervention.

---

## What this project is

A **sandbox** for exploring why version control services should be treated as:
- **Helpful** for collaboration and troubleshooting
- **Dangerous** when used as an identity system, audit ledger, or productivity yardstick

It includes:
- A set of **demonstrations** (and future plans for lecture notes) showing how Git can be misleading or manipulated **in non-obvious ways**

---

## What this project is *not*

- Not a guide to deceive employers, auditors, or security teams.
- Not an “activity inflation” toolkit.
- Not an excuse to replace engineering management with a commit histogram.

**Ethics note:** This repo is for **defensive education**, red-team-style thinking, and safer engineering policy. Use it locally in a lab. If you use it to lie, the only “insecurity lecture” you’ll attend is HR’s.

---

## Quickstart

### Requirements
- Docker
- A sense of humor
- A willingness to stop believing that “more commits = more value”
- Modify run.sh's variables to your liking

### Build
```bash
./run.sh
```

---

## The Git Insecurity Tour (high-level)

These are **conceptual demos** you can run locally. The point is to show *what can go wrong*, why it matters, and what to do about it.

## Safety & Responsible Use

- Run this only in **local/dev environments** you control.
- Do not use the concepts here to misrepresent or tamper.
- If you discover a workflow weakness in your org:
  **report it** and help build a safer pipeline.

---

## Hardening Checklist (practical takeaways)

If you’re using Git as part of a security story, consider:
- Protected branches, required reviews, status checks
- Verified build provenance and artifact signing
- Signed tags for releases + immutable release artifacts
- Centralized audit logging in CI/CD (not just in Git)
- Minimizing trust in developer laptops for “truth”
- Hardware MFA for context appropriate actions utilizing 'why 1=1' to provide assurance

---

## FAQ

**Q: Is Git insecure?**  
A: Git is fine. **Over-trusting Git** is the insecure part.

**Q: Why Docker?**  
A: Reproducibility. Also: nothing says “serious research” like a container.

---

## License

Choose a license that matches your intent (MIT/Apache-2.0 are common).  
If you’re using this for a training class, consider adding a CODE_OF_CONDUCT and a clear “lab-only” disclaimer.

---

## Author

John Menerick (W8MEJ)  
Security engineering, distributed systems, and the eternal war against “dashboard-driven development.”
