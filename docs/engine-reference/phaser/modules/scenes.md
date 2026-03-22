# Phaser Scenes Module

Last verified: 2026-03-22

## Scene Lifecycle

```
init(data?) → preload() → create() → update(time, delta) → shutdown()
```

| Method | Purpose |
|--------|---------|
| `init(data?)` | Receive data from scene transitions. Reset state here. |
| `preload()` | Load assets. Prefer dedicated Preloader scene. |
| `create()` | Create game objects, set up physics, bind events. |
| `update(time, delta)` | Game loop. Use `delta` for time-based movement. |
| `shutdown()` | Clean up listeners, timers, tweens. Required. |

## Basic Scene Template

```typescript
import Phaser from 'phaser';
import { EventBus, Events } from '../core/EventBus';

export class Game extends Phaser.Scene {
  private player!: Phaser.Physics.Arcade.Sprite;
  private cursors!: Phaser.Types.Input.Keyboard.CursorKeys;

  constructor() {
    super('Game');
  }

  create() {
    this.player = this.physics.add.sprite(400, 300, 'player');
    this.cursors = this.input.keyboard!.createCursorKeys();

    // Wire events
    EventBus.on(Events.PLAYER_DIED, this.onPlayerDied, this);

    // Cleanup on shutdown
    this.events.on('shutdown', this.shutdown, this);
  }

  update(_time: number, delta: number) {
    this.handleInput(delta);
  }

  private handleInput(delta: number) {
    const speed = 200 * (delta / 1000);
    // Movement logic...
  }

  private onPlayerDied() {
    this.scene.start('GameOver');
  }

  private shutdown() {
    EventBus.off(Events.PLAYER_DIED, this.onPlayerDied, this);
  }
}
```

## Scene Transitions

```typescript
// Start new scene (stops current)
this.scene.start('GameOver', { score: gameState.score });

// Launch parallel (overlay)
this.scene.launch('HUD');

// Pause/resume
this.scene.pause('Game');
this.scene.resume('Game');

// Stop scene
this.scene.stop('HUD');

// Restart current
this.scene.restart({ level: 2 });
```

## Preloader Pattern

```typescript
export class Preloader extends Phaser.Scene {
  constructor() {
    super('Preloader');
  }

  preload() {
    // Progress bar
    const width = this.cameras.main.width;
    const height = this.cameras.main.height;

    const progressBar = this.add.rectangle(width / 2, height / 2, 0, 30, 0xffffff);
    const progressBox = this.add.rectangle(width / 2, height / 2, 320, 40, 0x222222);

    this.load.on('progress', (value: number) => {
      progressBar.width = 300 * value;
    });

    this.load.on('complete', () => {
      progressBar.destroy();
      progressBox.destroy();
    });

    // Load all assets
    this.load.atlas('sprites', 'assets/sprites.png', 'assets/sprites.json');
    this.load.audio('bgm', ['assets/audio/bgm.ogg', 'assets/audio/bgm.mp3']);
  }

  create() {
    this.scene.start('Game');
  }
}
```

## Parallel Scenes (UI Overlay)

```typescript
// In Game scene
create() {
  // ... setup game
  this.scene.launch('HUD');
}

// HUD scene runs in parallel
export class HUD extends Phaser.Scene {
  create() {
    const scoreText = this.add.text(16, 16, 'Score: 0', { fontSize: '24px' });

    EventBus.on(Events.SCORE_CHANGED, (data) => {
      scoreText.setText(`Score: ${data.score}`);
    });
  }
}
```

## Cross-Scene Communication

### EventBus (Recommended)
```typescript
// Emit from any scene
EventBus.emit(Events.PLAYER_DIED, { lives: 2 });

// Listen in another scene
EventBus.on(Events.PLAYER_DIED, (data) => {
  this.updateLivesDisplay(data.lives);
});
```

### Registry (Simple Data)
```typescript
// Set
this.registry.set('score', 100);

// Get
const score = this.registry.get('score');

// Listen for changes
this.registry.events.on('changedata-score', (_parent, value) => {
  console.log('Score changed:', value);
});
```

## Scene Sleep vs Stop

| Method | Behavior | Use Case |
|--------|----------|----------|
| `scene.sleep()` | Pauses update, keeps objects in memory | Pause menu, frequent returns |
| `scene.stop()` | Destroys scene objects | Clean restart, scene transitions |

```typescript
// Pause menu pattern
this.scene.pause('Game');
this.scene.launch('PauseMenu');

// Resume
this.scene.stop('PauseMenu');
this.scene.resume('Game');
```