# Phaser Input Module

Last verified: 2026-03-22

## Keyboard Input

### Cursor Keys
```typescript
const cursors = this.input.keyboard!.createCursorKeys();

// Check in update
if (cursors.left.isDown) {
  player.setVelocityX(-200);
} else if (cursors.right.isDown) {
  player.setVelocityX(200);
}
```

### Custom Keys
```typescript
const spaceKey = this.input.keyboard!.addKey(Phaser.Input.Keyboard.KeyCodes.SPACE);
const wasd = {
  up: this.input.keyboard!.addKey('W'),
  down: this.input.keyboard!.addKey('S'),
  left: this.input.keyboard!.addKey('A'),
  right: this.input.keyboard!.addKey('D'),
};

// Just pressed (single trigger)
if (Phaser.Input.Keyboard.JustDown(spaceKey)) {
  player.jump();
}
```

### Keyboard Events
```typescript
// Key-specific events
this.input.keyboard!.on('keydown-SPACE', () => {
  player.jump();
});

// Any key
this.input.keyboard!.on('keydown', (event: KeyboardEvent) => {
  console.log('Key pressed:', event.key);
});
```

## Pointer/Mouse Input

### Click Detection
```typescript
// Global pointer
this.input.on('pointerdown', (pointer: Phaser.Input.Pointer) => {
  console.log('Clicked at:', pointer.x, pointer.y);
});

// Object click
sprite.setInteractive();
sprite.on('pointerdown', (pointer: Phaser.Input.Pointer) => {
  sprite.setTint(0xff0000);
});
```

### Interactive Objects
```typescript
sprite.setInteractive({
  useHandCursor: true, // Cursor changes to hand
  pixelPerfect: true,  // Click only on non-transparent pixels
  alphaTolerance: 1,
});

// Hover effects
sprite.on('pointerover', () => sprite.setTint(0xcccccc));
sprite.on('pointerout', () => sprite.clearTint());
```

### Drag
```typescript
sprite.setInteractive();
this.input.setDraggable(sprite);

this.input.on('drag', (pointer: Phaser.Input.Pointer, gameObject: Phaser.GameObjects.Sprite, dragX: number, dragY: number) => {
  gameObject.x = dragX;
  gameObject.y = dragY;
});
```

## Mobile Touch Input (60/40 Rule)

### Touch Detection
```typescript
const isMobile = this.sys.game.device.os.android ||
                 this.sys.game.device.os.iOS ||
                 this.sys.game.device.os.iPad;

const hasTouch = 'ontouchstart' in window || navigator.maxTouchPoints > 0;
```

### Virtual Buttons
```typescript
// Left/right half screen
this.input.on('pointerdown', (pointer: Phaser.Input.Pointer) => {
  if (pointer.x < this.scale.width / 2) {
    this.touchLeft = true;
  } else {
    this.touchRight = true;
  }
});

this.input.on('pointerup', () => {
  this.touchLeft = false;
  this.touchRight = false;
});
```

### Virtual Joystick
```typescript
let joystickAngle = 0;
let joystickDistance = 0;
const joystickRadius = 60;
const joystickBase = this.add.circle(100, 500, joystickRadius, 0x333333);
const joystickThumb = this.add.circle(100, 500, 30, 0x666666);

this.input.on('pointermove', (pointer: Phaser.Input.Pointer) => {
  if (pointer.isDown && pointer.x < 200) {
    const dx = pointer.x - joystickBase.x;
    const dy = pointer.y - joystickBase.y;
    const distance = Math.min(Math.sqrt(dx * dx + dy * dy), joystickRadius);
    const angle = Math.atan2(dy, dx);

    joystickAngle = angle;
    joystickDistance = distance / joystickRadius;

    joystickThumb.x = joystickBase.x + Math.cos(angle) * distance;
    joystickThumb.y = joystickBase.y + Math.sin(angle) * distance;
  }
});
```

## Input Abstraction Pattern

Merge all input sources into a single state object:

```typescript
// In Scene
private inputState = {
  left: false,
  right: false,
  jump: false,
  shoot: false,
};

update(time: number, delta: number) {
  // Keyboard
  this.inputState.left = this.cursors.left.isDown || this.wasd.left.isDown;
  this.inputState.right = this.cursors.right.isDown || this.wasd.right.isDown;
  this.inputState.jump = Phaser.Input.Keyboard.JustDown(this.spaceKey);
  this.inputState.shoot = Phaser.Input.Keyboard.JustDown(this.ctrlKey);

  // Touch (merge with keyboard)
  if (this.isMobile) {
    this.inputState.left = this.inputState.left || this.touchLeft;
    this.inputState.right = this.inputState.right || this.touchRight;
    this.inputState.jump = this.inputState.jump || this.touchJump;
    this.inputState.shoot = this.inputState.shoot || this.touchShoot;
  }

  // Pass to player (input-source-agnostic)
  this.player.update(time, delta, this.inputState);
}
```

## Minimum Touch Targets

| Element | Minimum Size |
|---------|--------------|
| Buttons | 44x44px |
| Collectibles | 7-8% of GAME.WIDTH |
| Player | 12-15% of GAME.WIDTH |

## Input Types by Game Genre

| Game Type | Mobile Input | Desktop |
|-----------|-------------|---------|
| Platformer | Tap left/right + tap-to-jump | Arrow keys / WASD |
| Runner | Tap / swipe up | Space / Up |
| Puzzle | Tap targets (44px min) | Click |
| Shooter | Virtual joystick + tap-to-fire | Mouse + WASD |
| Top-down | Virtual joystick | Arrow keys / WASD |

## Gamepad Support

```typescript
// Check for gamepad
this.input.gamepad!.once('connected', (pad: Phaser.Input.Gamepad.Gamepad) => {
  console.log('Gamepad connected:', pad.id);
});

// Poll in update
if (this.input.gamepad!.total > 0) {
  const pad = this.input.gamepad!.getPad(0);
  if (pad.left) player.setVelocityX(-200);
  if (pad.right) player.setVelocityX(200);
  if (pad.A) player.jump();
}
```