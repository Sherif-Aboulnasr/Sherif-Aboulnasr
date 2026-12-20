# Centurion

**A native macOS workspace for Claude Code and Codex** · [Sherif Aboulnasr](https://github.com/Sherif-Aboulnasr)

I wanted to restart my workspace while a coding agent was still working. Reopening the same project and seeing its history wouldn’t help if the process doing the work had already stopped.

I built Centurion with SwiftUI and AppKit to manage coding sessions across projects. The key decision was to let terminal processes run independently of the app window.

## What happens during a restart

| Stage | What happens |
| --- | --- |
| Before | I can launch and monitor several coding agents across projects. |
| During | The workspace closes while the terminal processes continue running independently. |
| After | The workspace reconnects to the existing sessions. |

In a restart test, **all 16 active terminal sessions reconnected**.

## Keeping context

A running terminal preserves the process. I also added persistent handoffs so I could leave the next agent a record of what changed and what still needed attention. For example, I can pass along which tests failed and which part of a change needs review.

[Cross Flow · Source code on GitHub](https://github.com/Sherif-Aboulnasr/crossflow)
