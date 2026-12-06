# 01 · Job email triage

> Status: planned. Code and demo land with the first episode.

**Problem:** job-search emails (applications, recruiter messages, rejections, interview invites) get lost in a busy inbox.

**Agent:** reads new emails, labels each one, pulls out company, role and next step, and drafts a reply for the ones that need one. You approve every reply.

## Run it

```bash
cp .env.example .env   # add your API key
pip install -r requirements.txt
python src/main.py
```

## What I learned

_Written after the build._
