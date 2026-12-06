# AI Automation Challenges

**One real-life task, automated with AI agents, every week.** Each challenge is a small, working project you can run in under 10 minutes, with the code, a short write-up and a demo.

Can you do it in fewer lines, or make it smarter? Fork it and open a PR.

## Challenges

| # | Challenge | What it automates | Stack | Demo |
| --- | --- | --- | --- | --- |
| 01 | [Job email triage](01-job-email-triage/) | Sorts job-related emails and drafts replies | Python, LLM tool use | _coming soon_ |

## How each folder is laid out

```
NN-challenge-name/
  README.md     the problem, how the agent solves it, how to run it, what I learned
  src/          the code
  demo.gif      15 to 30 seconds of it working
  .env.example  every key the code needs, with no real values
```

## Rules I follow

- Real tasks only, things people actually spend time on.
- Runs locally with one API key. No paid tools beyond the model.
- Never commit keys: copy `.env.example` to `.env`, which is git-ignored.

## License

MIT
