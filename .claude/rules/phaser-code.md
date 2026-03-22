---
paths:
  - "src/core/**"
  - "src/scenes/**"
  - "src/objects/**"
  - "src/systems/**"
---

# Phaser Code Rules

## Architecture (Non-Negotiable)

### EventBus Pattern
- ALL cross-module communication MUST go through EventBus singleton
- Event names MUST use `domain:action` format (e.g., `player:died`, `score:changed`)
- Define all events as constants in `EventBus.ts` — NEVER use string literals
- ALWAYS clean up EventBus listeners in scene `shutdown()`

### GameState Pattern
- Single centralized GameState singleton with `reset()` method
- Systems read state directly, mutate via methods or events
- State values MUST come from Constants

### Constants Pattern
- ALL magic numbers, colors, timings, speeds MUST be in `Constants.ts`
- ZERO hardcoded values in game logic
- Group by domain: GAME, PLAYER, ENEMY, UI, COLORS, AUDIO

## Scene Rules

- Scene lifecycle: `init()` → `preload()` → `create()` → `update(time, delta)` → `shutdown()`
- Load assets in `preload()` or dedicated Preloader scene — NEVER in `create()`
- Keep `update()` lean — delegate to subsystems
- ALWAYS implement `shutdown()` to clean up EventBus listeners
- Use `delta / 1000` for frame-rate independent movement

## Mobile-First (60/40 Rule)

- ALL games MUST support both desktop AND mobile
- Minimum touch target: **44x44px**
- Entity sizing:
  - Player: 12-15% of `GAME.WIDTH`
  - Collectibles/hazards: 7-8% of `GAME.WIDTH`
- NEVER define entity HEIGHT as `GAME.HEIGHT * ratio` — breaks aspect ratio on portrait
- Abstract input into `inputState` object — merge keyboard + touch

## Physics

- Choose ONE physics engine: Arcade (most 2D) or Matter.js (complex physics)
- NEVER mix physics engines in the same game
- ALWAYS wire colliders: call `physics.add.collider()` or `overlap()`
- Use object pooling for frequently spawned objects

## Performance

- Use texture atlases — NOT individual sprite images
- Object pooling with `Phaser.Physics.Arcade.Group` + `maxSize`
- Disable physics for off-screen objects: `body.enable = false`
- Use `BitmapText` for frequently updated text (scores, timers)

## Examples

**Correct** (EventBus + Constants):

```typescript
// Constants.ts
export const PLAYER = {
  SPEED: 200,
  JUMP_FORCE: -450,
  MAX_HEALTH: 100,
};

// EventBus.ts
export const Events = {
  PLAYER_JUMP: 'player:jump',
  PLAYER_DIED: 'player:died',
} as const;

// Game.ts
EventBus.emit(Events.PLAYER_JUMP);
this.player.setVelocityY(PLAYER.JUMP_FORCE);
```

**Incorrect** (violations):

```typescript
// VIOLATION: Hardcoded values
this.player.setVelocityY(-400);

// VIOLATION: String literal event
EventBus.emit('playerJump');

// VIOLATION: Entity height from GAME.HEIGHT
PLAYER: {
  WIDTH: GAME.WIDTH * 0.1,
  HEIGHT: GAME.HEIGHT * 0.15,  // Breaks on portrait!
}
```