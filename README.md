# Winthermannen

Stockholm, Sweden

I build software by combining AI agents and models into a workflow that stays
cost-effective and efficient without giving up output quality. I use Firstmate
to supervise task execution and Herdr to manage parallel agent sessions, choosing
the model and effort level that fit each task.

## How I build

- **Multi-model workflow:** I route work across different AI models — lighter
  models for simple edits and stronger reasoning models for complex or ambiguous
  tasks.
- **Orchestrated agents:** Firstmate runs and supervises the work while Herdr
  keeps the agent sessions organized and reviewable.
- **Cost-aware by design:** model choice and effort are matched to each task
  rather than fixed for everything.
- **Tested and documented:** calculation logic is covered by tests, with formulas
  and limitations written down.

## Selected projects

**The Battery Dilemma** — an application that helps Swedish households plan
electricity use around solar panels, a home battery, an electric car, a heat pump
and hourly prices.
Built with Python, FastAPI, vanilla JavaScript and SQLite.
[Repository](https://github.com/Winthermannen/the-battery-dilemma)

**CrowdPulse** — a forecasting experiment on the 2027 French presidential election.
It compares the crowd (Polymarket's implied odds) with an independent AI jury of
Claude and DeepSeek, records both every day, and emails an alert when they
disagree by 3 percentage points or more. The election result settles who was
right, scored with a multi-class Brier score.
Built with Python, GitHub Actions and an MCP server.
[Repository](https://github.com/Winthermannen/crowdpulse-french-election-2027) ·
[Live dashboard](https://winthermannen.github.io/crowdpulse-french-election-2027/)

## Links

- GitHub: [@Winthermannen](https://github.com/Winthermannen)
