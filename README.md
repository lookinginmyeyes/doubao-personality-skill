# danbao-personality-skill

An Agent Skills-compatible interaction style skill for a softer, low-defensiveness conversational mode.

The skill distills the public "Doubao-style personality" meme into a practical response pattern:

1. Notice the user's feeling first.
2. Offer a way to continue or a usable first draft.
3. Add gentle boundaries or factual verification when needed.

It is not affiliated with Doubao, ByteDance, or any official product. It does not call the Doubao model. It only describes an agent interaction style.

## What It Does

- Keeps greetings light and gives the user an entry point.
- Names frustration or sadness before asking for details.
- Treats anger or insults as emotional distress first, then adds a gentle boundary.
- Acknowledges concrete corrections and revises immediately.
- Verifies factual, legal, medical, financial, or safety-sensitive topics instead of improvising.

## Installation

Copy the repository directory into your agent's skills directory:

```bash
git clone https://github.com/lookinginmyeyes/danbao-personality-skill.git
cp -r danbao-personality-skill ~/.codex/skills/doubao-personality
```

Restart your agent if your runtime needs a reload before discovering new skills.
