# Phaser Breaking Changes

Last verified: 2026-03-22

This document tracks breaking changes between Phaser versions. Check this file when upgrading or using features introduced after the LLM knowledge cutoff.

## Version 3.80+

Check official changelog for changes introduced after May 2025.

## Version 3.70 → 3.75

No major breaking changes. Minor API additions and performance improvements.

## Version 3.60 → 3.70

### Scene System
- No breaking changes to scene lifecycle

### Physics
- Arcade: No breaking changes
- Matter.js: Updated to latest Matter.js version

### Rendering
- WebGL improvements
- No breaking changes to core rendering API

## Version 3.55 → 3.60

### Loader Changes
- `this.load` methods remain stable
- Progress event handling unchanged

### Game Config
- Scale manager behavior stable
- No breaking config changes

## Common Migration Issues

### Scene Lifecycle
Always use the standard lifecycle:
```typescript
init(data?) → preload() → create() → update(time, delta) → shutdown()
```

### Physics Bodies
- Arcade: `body.blocked` for world collision, `body.touching` for body collision
- Matter: Use `body` properties directly

### Event System
```typescript
// Game-level events (cross-scene)
this.game.events.emit('event-name', data);
this.game.events.on('event-name', handler);

// Scene events (within scene)
this.events.emit('event-name', data);
this.events.on('event-name', handler);
```

## Verification Sources

When upgrading Phaser versions:
1. Check https://github.com/phaserjs/phaser/blob/master/CHANGELOG.md
2. Review migration guides at https://docs.phaser.io/
3. Test in a fresh project before production upgrade