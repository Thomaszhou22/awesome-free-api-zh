# Contributing to Awesome Free API

First of all, thank you for taking the time to contribute! 🎉

## Quick Rules

1. **Every API must have a genuine free tier** — not just a trial, not just credits that expire in 7 days
2. **Must be accessible from mainland China** — if VPN is needed, note it with ⚠️
3. **Real limitations must be documented** — credit card requirements, rate limits, region locks
4. **One API per PR** — makes review faster and keeps the git history clean

## Format

### Adding a New API to an Existing Category

Add a row to the alternatives table:

```markdown
| [API Name](https://example.com) | Free tier details | ❌ No card / ⚠️ Card needed | ✅ Direct / ⚠️ VPN needed | Brief note about what makes it special |
```

### Adding a New Category

Create a new section following this template:

```markdown
## Category Name

### ⭐ Best Pick: API Name

| | |
|---|---|
| **URL** | https://... |
| **Auth** | 🔑 API Key / 🌐 No auth |
| **Free Tier** | Specific numbers |
| **Limitations** | ✅/⚠️/❌ with explanation |
| **China Access** | ✅/⚠️/❌ |

One-line summary of why this is the top pick.

### Alternatives

| API | Free Tier | Card? | China? | Notes |
|-----|-----------|-------|--------|-------|
| ... | ... | ... | ... | ... |
```

### Symbols

| Symbol | Meaning |
|--------|---------|
| ⭐ | Top pick |
| ✅ | No issues — works out of the box |
| ⚠️ | Has limitations — read the note |
| ❌ | Major caveats |
| 🔑 | API key required |
| 🌐 | No auth needed |

## Quality Standards

Before submitting, please verify:

- [ ] The API is still alive (test the endpoint)
- [ ] The free tier details are current (check the pricing page)
- [ ] China accessibility is accurately described
- [ ] The link works and points to the official documentation

## Updating an Existing Entry

If you notice outdated information:

1. Test the API yourself
2. Note what changed (pricing, rate limits, shutdown, etc.)
3. Submit a PR with the corrected info

## Removing a Dead API

If an API has shut down or removed its free tier:

1. Open an issue with the API name and evidence
2. Submit a PR removing it from the list

## Language

- README.md is in English
- README_zh.md is in Chinese
- Both should be updated together when possible
- If you only speak one language, that's fine — submit what you can

## Questions?

Open an issue and we'll help you out.
