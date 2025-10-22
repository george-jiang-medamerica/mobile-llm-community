# Community Flows

This directory contains community-created conversation flows for the Mobile LLM app.

## Directory Structure

```
community-flows/
├── education/          # Educational flows (math, science, history, etc.)
├── language-learning/  # Language practice flows
├── entertainment/      # Games, storytelling, creative writing
└── productivity/       # Work-related flows (planning, brainstorming, etc.)
```

## Flow File Format

Each flow is a JSON file with this structure:

```json
{
  "flow": {
    "id": "unique-flow-id",
    "name": "Display Name",
    "icon": "🔢",
    "description": "What this flow does",
    "useLocalLLM": true,
    "category": "education",
    "initialStateId": "welcome",
    "states": [
      {
        "id": "welcome",
        "name": "Welcome State",
        "systemPrompt": "Instructions for the AI's behavior in this state",
        "prompt": "Message shown when entering this state",
        "allowFreeChat": true,
        "transitions": [
          {
            "targetStateId": "next-state",
            "buttonLabel": "Go Next ➡️",
            "buttonIcon": "➡️"
          }
        ]
      }
    ]
  },
  "metadata": {
    "author": "your-github-username",
    "created": "YYYY-MM-DD",
    "downloads": 0,
    "rating": 0,
    "githubUrl": "link-to-this-file"
  }
}
```

## Field Descriptions

### Flow Object

- `id` (string): Unique identifier (e.g., "spanish-conversation-001")
- `name` (string): Display name shown in app
- `icon` (string): Emoji icon
- `description` (string): What the flow does
- `useLocalLLM` (boolean): Always `true` for on-device inference
- `category` (string): Directory name (education, language-learning, etc.)
- `initialStateId` (string): ID of the starting state
- `states` (array): Array of conversation states

### State Object

- `id` (string): Unique state identifier
- `name` (string): State name (for reference)
- `systemPrompt` (string): Instructions for AI behavior in this state
- `prompt` (string): Message displayed when entering this state
- `allowFreeChat` (boolean): If true, user can chat freely; if false, must use transitions
- `transitions` (array): Buttons to navigate to other states

### Transition Object

- `targetStateId` (string): ID of the state to transition to
- `buttonLabel` (string): Text shown on button
- `buttonIcon` (string): Emoji for button (optional)

### Metadata Object

- `author` (string): Your GitHub username
- `created` (string): Date created (YYYY-MM-DD format)
- `downloads` (number): Start at 0
- `rating` (number): Start at 0
- `githubUrl` (string): URL to this file on GitHub

## How to Contribute

### Method 1: Direct PR (Recommended)

1. Fork this repository
2. Create your flow JSON file in the appropriate category folder
3. Test it using the QR export/import feature in the app
4. Submit a Pull Request with:
   - Flow file in correct category
   - Clear description of what it does
   - Any special instructions

### Method 2: Share via QR

1. Create your flow in the Mobile LLM app
2. Export as QR code
3. Share the QR code in GitHub Discussions
4. Community members can scan to import

## Quality Guidelines

### Good Flows

✅ Clear, specific system prompts
✅ Helpful initial messages
✅ Logical state transitions
✅ Appropriate for all ages (unless marked otherwise)
✅ Original content
✅ Well-tested

### Avoid

❌ Offensive or inappropriate content
❌ Very long system prompts (keep under 200 words)
❌ Too many states (5-10 is ideal)
❌ Dead-end states with no transitions
❌ Copyrighted material

## Examples

See the existing flows:
- **language-learning/spanish-conversation.json** - Language practice
- **education/math-tutor.json** - Educational tutor

## Testing Your Flow

Before submitting:

1. Create the flow in the app
2. Export as QR code
3. Import it on another device
4. Test all states and transitions
5. Verify AI responses are appropriate

## License

All flows submitted to this repository are under MIT License.

## Questions?

- Open a GitHub Issue
- Join the discussions
- Check the main Mobile LLM documentation

---

**Repository:** https://github.com/mobile-llm-community/flows
