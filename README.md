# Claude AI Projects

Practical automation projects built with Claude and Claude Code. I have completed the **Claude 101** and **Claude Code 101** courses.
I am an automotive software engineer (embedded systems, MATLAB/Simulink, AUTOSAR, Python) based in Munich. These projects apply the same engineering habits I use at work (clear requirements, traceable data, human sign-off on critical steps) to everyday AI-assisted workflows.

## Projects

| Project | What it does | Status |
|---|---|---|
| [job-search-agent](job-search-agent/) | An assistant that finds current job openings, scores them against a profile, drafts tailored applications, and keeps a tracker, with me approving every application | Working, in daily use |
| [lesson-video-pipeline](lesson-video-pipeline/) | A workflow that turns course lessons into short, captioned study videos for faster learning | Working |

## What these projects show

- **Workflow design:** splitting a messy real-world task into search, score, draft, approve, apply and track steps.
- **Human in the loop:** nothing is submitted without my explicit approval.
- **Honest output rules:** the assistant may only use facts from my own documents and must flag gaps instead of inventing skills.
- **Data hygiene:** deduplication across sources, live-posting checks, and a single tracker as the source of truth (the same mindset as my KNIME and Python data-quality work).
- **Tooling:** Claude with connectors and scheduled tasks, Python, spreadsheets, Gmail and browser automation.

## Privacy note

This repo contains the design, rules and example configuration only. Personal documents (CV, certificates, photo), real tracker data, credentials and contact details are intentionally not included. See `.gitignore`.

## Author

Soorya Narayanan Ganesan, [LinkedIn](https://www.linkedin.com/in/soorya-narayanan-ganesan-79a785176)

## License

MIT, see [LICENSE](LICENSE).
