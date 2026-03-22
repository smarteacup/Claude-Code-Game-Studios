# Phaser Deprecated APIs

Last verified: 2026-03-22

This document tracks deprecated Phaser APIs and their recommended replacements.

## Currently Deprecated

| Deprecated API | Replacement | Notes |
|----------------|-------------|-------|
| `Phaser.GameObjects.Text` (frequent updates) | `Phaser.GameObjects.BitmapText` | Text creates canvas per instance; use BitmapText for scores/UI |
| `this.load.image()` (many individual images) | `this.load.atlas()` | Use texture atlases to reduce draw calls |
| Individual sprite loading | Texture atlas with `this.load.atlas()` | Better batching, fewer draw calls |
| `setInteractive()` on Zone with overlay graphics | Container + Graphics + Text pattern | Avoids z-order issues |

## Anti-Patterns (Not Deprecated, But Avoid)

| Pattern | Problem | Solution |
|---------|---------|----------|
| Creating objects in `update()` | GC spikes, stutter | Object pooling with Groups |
| String literals for events | No type safety, typos | Define events as constants |
| Hardcoded values | Hard to tune, regress | Constants.ts file |
| Frame-dependent logic | Variable game speed | Use `delta / 1000` |
| `this.load` in `create()` | Assets not ready | Load in `preload()` or Preloader scene |
| Deep Container nesting | Breaks WebGL batching | Keep containers shallow, use Groups |
| Mix Arcade + Matter in same game | Physics conflicts | Choose one physics engine |

## Event Naming (Convention)

Use `domain:action` format consistently:

```typescript
// Good
export const Events = {
  PLAYER_JUMP: 'player:jump',
  PLAYER_DIED: 'player:died',
  SCORE_CHANGED: 'score:changed',
  GAME_RESTART: 'game:restart',
} as const;

// Avoid
emit('playerJump')
emit('PlayerDied')
emit('score-changed')
```

## Physics Selection

| Use Arcade | Use Matter.js |
|------------|---------------|
| Platformers | Physics puzzles |
| Top-down games | Ragdolls |
| Shooters | Complex shapes |
| Most 2D games | Constraints/joints |

Never mix physics engines in the same game.

## Object Pooling Pattern

```typescript
// Good - reuse from pool
const bullet = this.pool.getFirstDead(false);
if (bullet) {
  bullet.setActive(true);
  bullet.setVisible(true);
  bullet.body.enable = true;
  bullet.setPosition(x, y);
}

// Avoid - creates new object every time
const bullet = this.physics.add.sprite(x, y, 'bullet');
```

## Verification

For APIs introduced after May 2025, always check:
1. https://docs.phaser.io/api/
2. https://github.com/phaserjs/phaser/blob/master/CHANGELOG.md