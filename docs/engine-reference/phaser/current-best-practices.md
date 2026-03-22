# Phaser Current Best Practices

Last verified: 2026-03-22

## Architecture (Non-Negotiable)

### EventBus Pattern
All cross-module communication MUST go through a singleton EventBus:

```typescript
// src/core/EventBus.ts
import Phaser from 'phaser';

export const EventBus = new Phaser.Events.EventEmitter();

export const Events = {
  // Game events
  GAME_START: 'game:start',
  GAME_OVER: 'game:over',
  GAME_RESTART: 'game:restart',

  // Player events
  PLAYER_JUMP: 'player:jump',
  PLAYER_DIED: 'player:died',
  PLAYER_DAMAGED: 'player:damaged',

  // Score events
  SCORE_CHANGED: 'score:changed',

  // Spectacle events
  SPECTACLE_ENTRANCE: 'spectacle:entrance',
  SPECTACLE_HIT: 'spectacle:hit',
  SPECTACLE_COMBO: 'spectacle:combo',
} as const;
```

### GameState Pattern
Single source of truth with clean reset:

```typescript
// src/core/GameState.ts
import { PLAYER, GAME } from './Constants';

class GameState {
  score = 0;
  bestScore = 0;
  health = PLAYER.MAX_HEALTH;
  lives = PLAYER.STARTING_LIVES;
  started = false;
  paused = false;
  gameOver = false;
  level = 1;

  reset() {
    this.score = 0;
    this.health = PLAYER.MAX_HEALTH;
    this.lives = PLAYER.STARTING_LIVES;
    this.started = false;
    this.paused = false;
    this.gameOver = false;
    this.level = 1;
    // bestScore persists
  }
}

export const gameState = new GameState();
```

### Constants Pattern
All values centralized:

```typescript
// src/core/Constants.ts
const DPR = Math.min(window.devicePixelRatio || 1, 2);
const isPortrait = window.innerHeight > window.innerWidth;
const designW = isPortrait ? 540 : 960;
const designH = isPortrait ? 960 : 540;

export const PX = canvasW / designW; // Scale factor

export const GAME = {
  WIDTH: canvasW,
  HEIGHT: canvasH,
  GRAVITY: 800 * PX,
  BACKGROUND_COLOR: '#1a1a2e',
};

export const PLAYER = {
  WIDTH: GAME.WIDTH * 0.12,    // 12% of width
  HEIGHT: GAME.WIDTH * 0.12 * 1.5, // Maintain aspect ratio
  SPEED: 200 * PX,
  JUMP_FORCE: -450 * PX,
  MAX_HEALTH: 100,
  STARTING_LIVES: 3,
  INVULNERABLE_MS: 500,
};

export const ENEMY = {
  SPEED: 80 * PX,
  POOL_SIZE: 10,
  SCORE_VALUE: 100,
};

export const UI = {
  MIN_TOUCH: 44,  // Minimum touch target
  BTN_W_RATIO: 0.25,
  BTN_H_RATIO: 0.08,
};

export const COLORS = {
  PRIMARY: 0x4a90d9,
  DANGER: 0xff4444,
  SUCCESS: 0x44ff44,
};
```

## Mobile-First Design (60/40 Rule)

### Entity Sizing
```typescript
// Good - percentage of width, maintains aspect ratio
PLAYER: {
  WIDTH: GAME.WIDTH * 0.12,
  HEIGHT: GAME.WIDTH * 0.12 * SPRITE_ASPECT,
}

// Bad - independent HEIGHT ratio breaks on portrait
PLAYER: {
  WIDTH: GAME.WIDTH * 0.08,
  HEIGHT: GAME.HEIGHT * 0.12,  // Wrong!
}
```

### Input Abstraction
```typescript
// Scene builds inputState from all sources
const inputState = {
  left: this.cursors.left.isDown || this.wasd.left.isDown || this.touchLeft,
  right: this.cursors.right.isDown || this.wasd.right.isDown || this.touchRight,
  jump: Phaser.Input.Keyboard.JustDown(this.spaceKey) || this.touchJump,
  shoot: Phaser.Input.Keyboard.JustDown(this.ctrlKey) || this.touchShoot,
};

// Player receives abstracted input
this.player.update(time, delta, inputState);
```

### Touch Detection
```typescript
const isMobile = this.sys.game.device.os.android ||
                 this.sys.game.device.os.iOS ||
                 this.sys.game.device.os.iPad;

const hasTouch = 'ontouchstart' in window || navigator.maxTouchPoints > 0;
```

## Scene Architecture

### No Title Screen Default
Boot directly into gameplay. Title screens are optional overlays.

### Scene Cleanup
```typescript
export class Game extends Phaser.Scene {
  create() {
    EventBus.on(Events.PLAYER_DIED, this.onPlayerDied, this);
    this.events.on('shutdown', this.cleanup, this);
  }

  private cleanup() {
    EventBus.off(Events.PLAYER_DIED, this.onPlayerDied, this);
    // Stop tweens, timers, etc.
  }
}
```

### Restart Flow
```typescript
// In GameOver scene
restart() {
  gameState.reset();
  EventBus.emit(Events.GAME_RESTART);
  this.scene.start('Game');
}
```

## Spectacle Events

Every player action should trigger visual feedback:

```typescript
// Emit on actions
EventBus.emit(Events.SPECTACLE_ENTRANCE, { entity: 'player' });
EventBus.emit(Events.SPECTACLE_HIT, { x, y, damage });
EventBus.emit(Events.SPECTACLE_COMBO, { combo: this.comboCount });
EventBus.emit(Events.SPECTACLE_STREAK, { streak: 5 });
```

## Performance Checklist

- [ ] Texture atlases (not individual sprites)
- [ ] Object pooling for projectiles/particles
- [ ] Delta-based movement (`speed * (delta / 1000)`)
- [ ] Disable physics for off-screen objects
- [ ] BitmapText for frequently updated text
- [ ] Minimum 44x44px touch targets
- [ ] Mute toggle for audio
- [ ] Scene cleanup in shutdown()

## Project Structure

```
src/
├── core/
│   ├── EventBus.ts
│   ├── GameState.ts
│   └── Constants.ts
├── scenes/
│   ├── Boot.ts
│   ├── Preloader.ts
│   ├── Game.ts
│   └── GameOver.ts
├── objects/
│   ├── Player.ts
│   └── Enemy.ts
├── systems/
│   └── AudioManager.ts
├── ui/
├── audio/
├── config.ts
└── main.ts
```