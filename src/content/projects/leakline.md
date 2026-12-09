---
title: Leakline
slug: leakline
description: "A working desktop scanner prototype built with Rust, Tauri, and React to investigate exposed secrets and configuration risks in local files."
technologies: [Rust, Tauri, React, JavaScript]
status: Active Development
category: Software / security
repository: https://github.com/CyberSteveon/leakline
featured: true
order: 1
visual: code
image:
  src: /images/projects/leakline.png
  alt: Leakline scan results showing eight potential secrets, nine files checked, zero scan warnings or errors, and an AWS access key finding with review guidance.
---
## A working desktop prototype

Leakline brings local file scanning into a desktop application. The core scanning workflow is functional; the interface and tool still need refinement.

## Updated results interface

The updated interface brings the scan summary, potential findings, file coverage, and scan warnings into one view. The screenshot shows eight potential secrets across nine checked files, with a selected finding's rule, location, scanner, and recommended action in a detail panel. Matched values and source lines are not displayed in that panel.

These counts describe the pictured scan, not a benchmark of detection accuracy. Findings still need review.

## How it fits together

The React interface connects to a Rust backend through Tauri commands. Users can select a directory, start or cancel a scan, follow progress, and review findings. The backend separates target validation, file discovery, native rules, scan management, and adapters for Gitleaks and Semgrep.

The native scanner provides pattern matching within the application. Gitleaks and Semgrep adapters are separate from that engine and were disabled in the reviewed build; the demonstrated scan used native rules only.

## Building with agents

I developed the working model using Antigravity’s agentic software development workflow. Exploring that style of development was an enjoyable part of the project, and it gave me hands-on exposure to a Rust, Tauri, and React application.

## Current focus

- Continue refining the redesigned GUI and results navigation.
- Refine the scanning behavior and overall workflow.
- Continue testing and evaluating the tool as it develops.

The project is a working prototype in active development, with more work ahead before a polished release.
