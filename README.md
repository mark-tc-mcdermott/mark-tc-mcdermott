### Mark McDermott · Senior Software Engineer in Test

I've spent more than 15 years shipping software and building the test systems that keep it shippable. From 2017 to 2026 I worked at Instructure on **Canvas** and **New Quizzes**. My work there covered production Rails and TypeScript as well as the automation, CI and load testing around it. That work was about taking stress and friction off developers: faster builds, fewer manual steps, shorter cycle times and tests they could trust. A better developer experience led to better end-user experiences, which ultimately improved the product's reputation and raised customer sentiment.

**Results at Instructure**

- Cut Jenkins builds from 38 to 8 minutes, including unit tests, image builds, linting and browser test setup.
- Cut production deploys from 3 days to as little as 25 minutes by automating publishing, dependency updates and validation in CI.
- Built one Selenium and Playwright approach where a test is written once, then runs as an integration test, a post-merge smoke test and a check on the deployed app.
- Eliminated flaky tests by fixing root causes, and built pre-merge tooling that flags likely-flaky tests to their authors.

**Stack**

| | |
|---|---|
| App code | Ruby on Rails · TypeScript · React · Vite · Python · GraphQL |
| Mobile | Swift · SwiftUI |
| Data | PostgreSQL, including query tuning |
| Infra | AWS · Terraform · Ansible · Docker |
| Observability | Datadog · Prometheus · Grafana · PagerDuty |
| Test automation | Selenium (Ruby and JS) · Playwright · Vitest · RSpec · JMeter · Grafana k6 |
| CI/CD | Jenkins · GitHub Actions, including a Jenkins → Actions migration |

On a later Kubernetes-based project at Instructure, I worked out deployment, testing and rollback. I'm still learning, and I'm now moving my home lab to Kubernetes with the goal of running a production-level personal project on it.

**AI-assisted engineering**

- Evals and guardrails for AI-generated tests, so generated code meets the same bar as hand-written code
- A fix-and-verify workflow: AI reproduces a bug from a ticket and drafts the fix and unit tests, then Playwright and Selenium check the behavior separately
- Playwright MCP verification loops that let an agent check its own UI changes in a real browser
- Claude Code skills for test-coverage quality analysis
- Claude and OpenAI APIs, with both cloud and local models

### What I'm working on

Personal projects. Most are private for now, and I'm happy to talk through any of them.

**Self-hosted LLM lab**

I run local models across several Macs and mini PCs, and built the tools that manage them:

- **model-gateway** (private): a Python/FastAPI gateway that speaks the Anthropic Messages API and routes Claude Code to local, tailnet or cloud LLMs. It translates Anthropic ↔ OpenAI in both directions, including streaming and tool calls, and is covered by more than 170 tests.
- **llm-ops** (private): a command-line manager that downloads, starts, stops and benchmarks models on a headless Mac mini, using llama.cpp, LM Studio and other runtimes.
- **llm-ops-app** (private): a web UI for the lab that also explains what each model parameter means. React, TanStack Query and Vite on a Hono API, tested with Vitest and Testing Library.
- **llm-monitoring** (private): Prometheus, Grafana and Alertmanager watching every LLM machine, with a custom Python exporter. Runs in Docker, with Kubernetes manifests in progress.
- **mlx-cluster-management** (private): runs MLX models on one Mac, or split across two over Thunderbolt 5 RDMA. In my benchmarks, a small model that fits on one Mac ran two to three times faster there than split across both, so it's worth splitting only when a model doesn't fit.
- [**llm-start**](https://github.com/mark-tc-mcdermott/llm-start) (public): a plain-English guide and one-line installer for running LM Studio on an 8 GB MacBook Neo, written for non-technical users.

**Playwright**

- **Playwright for Go** (private, in development): a native Go version of Playwright's API that talks to Chromium directly over the DevTools Protocol, with no Node.js and no third-party modules.
- **playwright-tools** (private, early): generates page object models from a live page, flags fragile locators, and estimates whether a codebase is too large for an LLM's context.

**Apps and tools**

- **Parade tracker** (private, in development): live GPS tracking of street parades for non-profit organizations. TypeScript and Hono, built to run on Cloudflare Workers or Node.
- **iOS catalog app** (private): a product-catalog app built in Swift and SwiftUI with MVVM and XCTest.
- **mac-sec-audit** (private): Claude Code skills and a Bash engine that check a Mac for signs of compromise, malware and weak settings, then compare each run with a known-good baseline.
- **airplay-ts** (private): makes AirPlay receivers on a Tailscale network show up on a Mac anywhere, by bridging Bonjour discovery that Tailscale doesn't carry.
- **claude-toolbox** (private): lint scripts for Rails, React, TypeScript, Python, Terraform, Playwright and more, with automatic stack detection.

Chicago · [LinkedIn](https://www.linkedin.com/in/markmcdermott)
