
## Part 1
Q1) Slow releases: Developers finish work quickly, but operations releases it only every three months. DevOps can use automation and continuous delivery to release small changes more often.
Poor teamwork and blame: Developers and operations work separately and blame each other when something goes wrong. DevOps encourages both teams to work together, share responsibility, and solve problems as one team.
Q2) Plan — GitHub Projects
Code — Git
Build — Maven
Test — JUnit
Release — GitHub Releases
Deploy — Docker
Operate — Ansible
Monitor — Prometheus
Q3) Culture: Team members help each other and share responsibility for the project.
Automation: Automatically run tests whenever someone pushes new code.
Lean: Break a large task into small tasks and complete them step by step.
Measurement: Track how many bugs are found and how long tasks take.
Sharing: Share notes, code, and lessons with all team members.
Q4) (a) Four DORA metrics
- Deployment Frequency: How often the team releases changes. (Speed)
- Lead Time for Changes: How long a code change takes to reach production. (Speed)
- Change Failure Rate: How often a release causes a problem. (Stability)
- Time to Restore Service: How long it takes to fix a service after a failure. (Stability)
(b) The Three Ways
- An automated test that fails a push within minutes: Feedback
- A blameless review after an outage: Continual Learning
- Releasing small changes every day instead of one big release every quarter: Flow
