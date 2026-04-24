# USPS Pickup Assistant Skill

A Codex skill for scheduling USPS package pickups in the browser using saved account data, standing preferences, and a final confirmation before submission.

## Included

- `usps-pickup-assistant/SKILL.md`
- `usps-pickup-assistant/agents/openai.yaml`
- `usps-pickup-assistant/references/profile.example.md`

## Setup

1. Copy `usps-pickup-assistant` into your Codex skills directory.
2. Duplicate `references/profile.example.md` to `references/profile.md`.
3. Fill in your own standing preferences.
4. Restart Codex.

## Usage

Say:

`schedule USPS pickup for me`

The skill is designed to handle the browser flow and stop right before the final USPS submission unless the user explicitly confirms that last step.

