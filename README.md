# Cloud AI Social Media Manager

Approval-first cloud social media manager for Instagram Reels and YouTube Shorts.

## Current status

This repository is the source-control home for the Floot-hosted project. The current hosted app is an initial responsive dashboard prototype.

Implemented in the hosted preview: overview dashboard, pipeline status, channel placeholders, sample research concepts, analytics placeholder, workflow explainer, and a visual pause control.

Not yet implemented or connected: live trend research, AI scripting, cloud video rendering, persistent approval records, Telegram bot, Instagram/YouTube OAuth and publishing, analytics ingestion, audit-log persistence, scheduled jobs.

All example ideas and chart bars are illustrative, not live data. No social accounts are authorized and no content is published. No paid services or API credits have been activated.

## Safety requirements

- Require explicit approval of the exact rendered video version before publishing.
- A changed or regenerated video must invalidate the previous approval.
- Publish only through official platform APIs.
- Keep credentials server-side.
- Do not purchase subscriptions, consume paid API credits, enable paid resources, or publish without the owner's explicit approval.

## Runtime

The current runnable preview is hosted in Floot. This GitHub repository is a source-control mirror and is not yet a standalone deployment; the dashboard currently uses Floot's seeded UI components and runtime.