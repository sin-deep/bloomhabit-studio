# BloomHabit Studio

An interactive habit-tracking and virtual garden web application built with HTML, CSS, and JavaScript.

## Overview
BloomHabit Studio turns daily habit check-ins into a visual garden progression without streak guilt. Every habit starts at zero (`Seed`), advances step-by-step (`Sprout` → `Bud` → `Bloom`) as daily targets are met, and adapts to low-energy periods using **Lite Mode**.

## Core Workflow Flowchart

```mermaid
flowchart TD
    A[Start at Day 1 · Seed = 0] --> B[Log Habit Steps +1 / -1]
    B --> C{Target Reached?}
    C -- Yes --> D[Plant Blooms + Notification]
    C -- No --> E[Partial Growth & 21-Day Credit]
    A --> F[Log Energy 1-5, Context Tag & Exam Day]
    F --> G{3 Low-Energy Days in a Row?}
    G -- Yes --> H[Suggest / Enable Lite Mode]
    G -- No --> I[Continue Normal Flow]
    D --> J[Click Next Day]
    E --> J
    H --> J
    I --> J
    J --> K[Archive Day to 7-Day & 21-Day History + Reset Steps to 0]
