<div align="center">

<img src="assets/chuchube-hero.jpg" alt="Chuchube — AI orchestration for engineering teams" width="640" />

<h1>Chuchube Workflow</h1>

<p>Turn one prompt into a coordinated team of coding agents.</p>

<p>
  <a href="https://workflow.chuchube.co/download">
    <img src="https://img.shields.io/badge/Download-macOS%20%26%20Windows-9046FF?style=for-the-badge" alt="Download Chuchube Workflow for macOS and Windows" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/platform-macOS%20(Apple%20Silicon)%20%7C%20Windows-4b5563" alt="Platforms: macOS Apple Silicon and Windows" />
  <img src="https://img.shields.io/badge/install-self%20updating-4b5563" alt="Self-updating install" />
</p>

</div>

Chuchube reads your real repository, plans a change as a graph of tracks, runs each track with its own coding agent in an isolated git worktree, and merges the passing ones back to your branch. You end up with real commits on a branch. No transcript to paste.

## Why it exists

Working with a single coding agent turns into a queue. You ask for the frontend, wait. Ask for the backend, wait. Then you ask it to sort out the merge conflict and paste the result into your editor yourself. Context leaks out between every turn, and you're the one holding the thread together.

Chuchube runs the work more like a small team. You write the brief once. It works out which parts can happen at the same time and which depend on each other, then puts a real coding agent on each part.

## How it works

Three moves: plan, run, merge.

### Plan
Describe what you want. The architect reads your repository and lays out a graph of tracks, some parallel and some dependent. You review and adjust the whole graph before a single agent starts.

### Run
Each track gets its own coding agent in its own git worktree, so they don't step on each other's files. They run at the same time, for real, and you can watch every terminal as it goes.

### Merge
When a track passes, it merges back into your base branch in dependency order. Real commits land on the branch you picked, ready to review.

<p align="center">
  <img src="assets/run-complete.png" alt="A finished Chuchube run: parallel tracks, live agent terminals, and merge-back to main" width="820" />
  <br />
  <sub>A finished run. Five tracks built in parallel, then merged back in order.</sub>
</p>

## Not your usual chat box

- Work is a graph you can see and rearrange, not a linear conversation you scroll through.
- It indexes and reads your actual code before it proposes or writes anything.
- Every track runs in its own worktree, then merges back in dependency order.
- You approve the plan first. Nothing runs until the graph looks right to you.
- Bring the coding CLI you already use. Claude, Codex, Gemini, and Kiro all plug in.

## It reads your repo before it writes a line

Before the first agent starts, Chuchube parses your repository with tree-sitter, embeds the symbols, and builds a vector index it can query while it plans. Ask for "OAuth login" and it already knows where your routes and auth code live, so the plan points at real files instead of guessing.

> [!NOTE]
> Local-first by design. Your source never leaves your machine, and you bring your own provider credentials, so no shared keys ship inside the app.

## Steer agents while they run

Each running track is a live terminal. Watch an agent work, type to nudge it mid-run, then let it finish and hand off to the next node. Launch `codex`, `kiro`, `gemini`, or `claude` per track, whichever you trust for that job.

<p align="center">
  <img src="assets/live-steering.png" alt="Live agent terminals in Chuchube, with per-track launch tabs for codex, kiro, gemini, and claude" width="820" />
  <br />
  <sub>Live agent terminals. Type to steer a track without stopping the run.</sub>
</p>

## Get the app

Desktop app for macOS and Windows. It updates itself, so you stay current after the first install. The full download page is at [workflow.chuchube.co/download](https://workflow.chuchube.co/download).

### macOS (Apple Silicon)

```bash
curl -fsSL https://workflow.chuchube.co/install.sh | bash
```

> [!TIP]
> The one-line installer is the smoothest path on macOS. It installs the app with no security prompt to click through.

> [!NOTE]
> Prefer a file? Download the `.dmg` from the [latest release](https://github.com/anhlamtruong/chuchube-workflow-ui/releases/latest) and drag **Chuchube Workflow** into Applications. The app isn't Apple-notarized yet, so the first time you open a browser-downloaded copy macOS says it can't be opened. To allow it:
> 1. Click **Done** in that dialog.
> 2. Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** (right-click → Open no longer works on macOS 15 and later).
>
> Or clear the flag once in Terminal, then open the app:
> ```bash
> /usr/bin/xattr -cr "/Applications/Chuchube Workflow.app"
> ```
> If nothing happens when you open it, an older copy may still be running: press Cmd+Option+Esc, force-quit "Chuchube Workflow" (or the older "AI Workflow Orchestrator"), then open it once and give it a minute to start.

### Windows

Download the installer from the [latest release](https://github.com/anhlamtruong/chuchube-workflow-ui/releases/latest) and run it. Windows may flag an unknown publisher; click **More info**, then **Run anyway**.

## What you need

- macOS on Apple Silicon, or Windows.
- An account or API access for at least one coding agent: Claude, Codex, Gemini, or Kiro.

## Under the hood

Chuchube plans with Google Gemini on Vertex AI and pulls code context through MongoDB Atlas Vector Search. The building runs on whichever agent you pick: Claude, OpenAI Codex, Gemini, or Kiro. The desktop app is built with Electron and talks to the cloud planner through a secure proxy, so no API keys are bundled in the download.

## What's new

Release notes for every version live on the [changelog](https://workflow.chuchube.co/changelog), and a copy is kept in [`patch-notes/`](patch-notes). The current build is v0.1.4, which organizes your work by project.

## Try it

Grab it from the [download page](https://workflow.chuchube.co/download) and describe your first change. Not ready to install yet? [Join the waitlist](https://docs.google.com/forms/d/e/1FAIpQLSciaz4PAeW2Sd2I48vvhMo7LWf4z4A1ztpqhuKTHF0GDBWoUw/viewform) and we'll keep you posted.
