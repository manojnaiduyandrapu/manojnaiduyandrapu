# Hi, I'm Manoj

I build AI agents that run without someone watching, and the tools to tell whether they are doing a good job.

## One agent, three projects

**[repo-caretaker](https://github.com/manojnaiduyandrapu/repo-caretaker)** is an always-on agent that looks after a GitHub repo. It sorts issues, reproduces bugs in a locked-down container, and asks a person before it posts anything. If its process is killed in the middle of a job, it picks up where it stopped and still posts only once.

**[caretaker-evals](https://github.com/manojnaiduyandrapu/caretaker-evals)** measures how good that agent is, next to simple rules and a one-line prompt. It publishes the weak results too: the agent never spoke when it should have stayed quiet, but it also missed more than half of the moments when it should have spoken.

**[agent-wakelog](https://github.com/manojnaiduyandrapu/agent-wakelog)** shows what an agent did, and why, across days of short wake-ups. I broke the agent in 12 ways to test the alerts. They caught 5 of the faults every time and a sixth in 4 runs of 5, and almost never noticed the other 6.

```mermaid
flowchart LR
    A[repo-caretaker<br>does the work] -->|traces| W[agent-wakelog<br>shows what happened]
    W -->|bad runs can become test cases| E[caretaker-evals<br>measures how well]
    E -->|what to fix| A
```

**Built with** Python, Postgres, LangGraph, OpenTelemetry, Docker, Grafana and Claude.

The quickest way in is the `repo-caretaker` demo. It plays two and a half weeks of a small repo in under a minute, and needs only Docker:

```bash
git clone https://github.com/manojnaiduyandrapu/repo-caretaker && cd repo-caretaker
docker compose run --rm --build demo
```
