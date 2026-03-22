# Phaser Engine — Version Reference

| Field | Value |
|-------|-------|
| **Engine Version** | Phaser 3.80+ |
| **Project Pinned** | 2026-03-22 |
| **Last Docs Verified** | 2026-03-22 |
| **LLM Knowledge Cutoff** | May 2025 |

## Knowledge Gap Warning

The LLM's training data covers Phaser 3 up to approximately version 3.70-3.75. Versions 3.76+ may have changes not reflected in training data. Always cross-reference this directory before suggesting Phaser API calls.

## Version Timeline

| Version | Release | Risk Level | Key Changes |
|---------|---------|------------|-------------|
| 3.60 | 2023 | LOW | Stable baseline |
| 3.70 | 2024 | LOW | Performance improvements, new effects |
| 3.75 | 2024 | LOW | Minor API additions |
| 3.80 | 2024-2025 | MEDIUM | Check for new features |
| 3.85+ | 2025+ | HIGH | Verify APIs before use |

## Official Resources

- **Documentation**: https://docs.phaser.io/
- **API Reference**: https://docs.phaser.io/api/
- **Examples**: https://labs.phaser.io/
- **GitHub**: https://github.com/phaserjs/phaser
- **Discord**: https://discord.gg/phaser

## Recommended Project Setup

```bash
# Use official Vite TypeScript template
npx degit phaserjs/template-vite-ts my-game
cd my-game
npm install
npm run dev
```

## Core Dependencies

```json
{
  "dependencies": {
    "phaser": "^3.80.0"
  },
  "devDependencies": {
    "vite": "^5.0.0",
    "typescript": "^5.0.0"
  }
}
```

## When to Verify APIs

Always check reference docs when using:
- New Phaser 3.70+ features
- WebGL rendering specifics
- Matter.js physics integration
- Custom pipelines or shaders
- Any API not commonly used in examples

## Verification Protocol

1. Check `deprecated-apis.md` for APIs you plan to use
2. Check `breaking-changes.md` for version transitions
3. Use WebSearch for APIs introduced after May 2025
4. Refer to official docs at https://docs.phaser.io/api/