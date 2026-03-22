# Phaser Rendering Module

Last verified: 2026-03-22

## Game Configuration

```typescript
// src/config.ts
import Phaser from 'phaser';
import { Boot } from './scenes/Boot';
import { Preloader } from './scenes/Preloader';
import { Game } from './scenes/Game';
import { GameOver } from './scenes/GameOver';
import { GAME } from './core/Constants';

export const config: Phaser.Types.Core.GameConfig = {
  type: Phaser.AUTO, // WebGL preferred, Canvas fallback
  width: GAME.WIDTH,
  height: GAME.HEIGHT,
  parent: 'game-container',
  backgroundColor: GAME.BACKGROUND_COLOR,

  scale: {
    mode: Phaser.Scale.FIT,
    autoCenter: Phaser.Scale.CENTER_BOTH,
  },

  render: {
    pixelArt: true, // For pixel art games
    antialias: false,
    roundPixels: true,
  },

  physics: {
    default: 'arcade',
    arcade: {
      gravity: { x: 0, y: GAME.GRAVITY },
      debug: false,
    },
  },

  scene: [Boot, Preloader, Game, GameOver],
};
```

## Responsive Canvas

```typescript
// Constants.ts - High-DPI support
const DPR = Math.min(window.devicePixelRatio || 1, 2);
const isPortrait = window.innerHeight > window.innerWidth;
const designW = isPortrait ? 540 : 960;
const designH = isPortrait ? 960 : 540;
const designAspect = designW / designH;

// Calculate canvas size
const deviceW = window.innerWidth * DPR;
const deviceH = window.innerHeight * DPR;

let canvasW: number, canvasH: number;
if (deviceW / deviceH > designAspect) {
  canvasW = deviceW;
  canvasH = Math.round(deviceW / designAspect);
} else {
  canvasW = Math.round(deviceH * designAspect);
  canvasH = deviceH;
}

// Scale factor for all absolute values
export const PX = canvasW / designW;

export const GAME = {
  WIDTH: canvasW,
  HEIGHT: canvasH,
};

// GameConfig scale settings
scale: {
  mode: Phaser.Scale.FIT,
  autoCenter: Phaser.Scale.CENTER_BOTH,
  zoom: 1 / DPR, // Compensate for DPR scaling
},
```

## Texture Atlases

### Creating Atlases
Use TexturePacker or free-tex-packer-cli:
```bash
# Export in JSON Hash format
texturepacker --format phaser --data atlas.json --sheet atlas.png sprites/
```

### Loading
```typescript
preload() {
  this.load.atlas('sprites', 'assets/sprites.png', 'assets/sprites.json');
}
```

### Using
```typescript
// Sprite from atlas
const player = this.add.sprite(400, 300, 'sprites', 'player-idle');

// Animation from atlas
this.anims.create({
  key: 'player-walk',
  frames: this.anims.generateFrameNames('sprites', {
    prefix: 'player-walk-',
    start: 1,
    end: 6,
    zeroPad: 2,
  }),
  frameRate: 10,
  repeat: -1,
});
```

## Object Pooling

### Group-based Pooling
```typescript
const enemies = this.physics.add.group({
  classType: Enemy,
  maxSize: 20,
  runChildUpdate: true,
});

// Spawn
const enemy = enemies.get(x, y);
if (enemy) {
  enemy.setActive(true);
  enemy.setVisible(true);
  enemy.body!.enable = true;
}

// Return to pool
enemy.setActive(false);
enemy.setVisible(false);
enemy.body!.enable = false;
```

## Rendering Optimization

### Camera Culling
Phaser automatically culls off-camera sprites. For custom objects:

```typescript
// Check if on camera
if (Phaser.Geom.Rectangle.Overlaps(
  this.cameras.main.worldView,
  this.getBounds()
)) {
  // Render/update
}
```

### Batch Rendering
- Use same texture for multiple sprites
- Avoid blend modes (ADD, MULTIPLY) when possible
- Use TileSprite for repeating backgrounds

### Off-screen Physics
```typescript
// Disable physics for off-screen objects
if (sprite.x < -100 || sprite.x > GAME.WIDTH + 100) {
  sprite.body!.enable = false;
} else {
  sprite.body!.enable = true;
}
```

## BitmapText for Performance

```typescript
// Load bitmap font
this.load.bitmapFont('font', 'assets/font.png', 'assets/font.xml');

// Use for frequently updated text (scores, timers)
const scoreText = this.add.bitmapText(16, 16, 'font', 'Score: 0', 24);

// Update without creating new canvas
scoreText.setText(`Score: ${score}`);
```

## Visual Effects

### Particles
```typescript
const emitter = this.add.particles(x, y, 'particle', {
  speed: { min: 100, max: 200 },
  scale: { start: 1, end: 0 },
  lifespan: 500,
  quantity: 10,
  maxParticles: 50, // Limit for mobile
});
```

### Tweens
```typescript
// Simple tween
this.tweens.add({
  targets: sprite,
  x: 600,
  duration: 1000,
  ease: 'Sine.easeInOut',
  yoyo: true,
  repeat: -1,
});

// Squash/stretch
this.tweens.add({
  targets: sprite,
  scaleX: 1.2,
  scaleY: 0.8,
  duration: 50,
  yoyo: true,
});
```

### Screen Shake
```typescript
// Light: 0.008, Medium: 0.015, Heavy: 0.025
this.cameras.main.shake(100, 0.015);
```

## Performance Checklist

- [ ] Texture atlases (not individual sprites)
- [ ] Object pooling for frequent spawns
- [ ] Delta-based movement
- [ ] Disable physics for off-screen objects
- [ ] BitmapText for frequently updated text
- [ ] Limit particles on mobile (15-20 max)
- [ ] Avoid creating objects in update()
- [ ] Use same texture for batching