# Phaser Physics Module

Last verified: 2026-03-22

## Physics Engine Selection

| Engine | Best For | Characteristics |
|--------|----------|-----------------|
| **Arcade** | Platformers, top-down, shooters, most 2D | Fast AABB, no rotation, simple bodies |
| **Matter.js** | Physics puzzles, ragdolls, complex shapes | Slower, polygons, constraints, joints |

**Never mix physics engines in the same game.**

## Arcade Physics

### Configuration
```typescript
// In GameConfig
physics: {
  default: 'arcade',
  arcade: {
    gravity: { x: 0, y: 800 },
    debug: false,
  },
}
```

### Body Types
```typescript
// Dynamic body (moves, responds to physics)
const player = this.physics.add.sprite(400, 300, 'player');
player.setCollideWorldBounds(true);
player.setBounce(0.2);
player.setDrag(100);

// Static body (immovable)
const platform = this.physics.add.staticSprite(400, 568, 'platform');
platform.refreshBody(); // After position changes
```

### Collision Detection
```typescript
// Physical collision (bodies separate)
this.physics.add.collider(player, platforms);

// Overlap detection (no separation)
this.physics.add.overlap(player, coins, collectCoin, null, this);

function collectCoin(player, coin) {
  coin.destroy();
  gameState.score += 10;
  EventBus.emit(Events.SCORE_CHANGED, { score: gameState.score });
}
```

### Body Properties
```typescript
// Size and offset
sprite.setSize(32, 48);
sprite.setOffset(8, 0);
sprite.setCircle(16); // Circular body

// Movement
sprite.setVelocityX(200);
sprite.setVelocityY(-400);
sprite.setAccelerationX(100);
sprite.setDragX(500);
sprite.setMaxVelocity(300, 600);

// Collision state
body.blocked.down  // World/tile collision
body.touching.down // Body collision
body.wasTouching   // Previous frame state
```

## Object Pooling

```typescript
export class BulletGroup extends Phaser.Physics.Arcade.Group {
  constructor(scene: Phaser.Scene) {
    super(scene.physics.world, scene, {
      classType: Bullet,
      maxSize: 30,
      runChildUpdate: true,
    });
  }

  fire(x: number, y: number, direction: number) {
    const bullet = this.getFirstDead(false) as Bullet | null;
    if (bullet) {
      bullet.fire(x, y, direction);
    }
    return bullet;
  }
}

class Bullet extends Phaser.Physics.Arcade.Sprite {
  fire(x: number, y: number, direction: number) {
    this.setPosition(x, y);
    this.setActive(true);
    this.setVisible(true);
    this.body!.enable = true;
    this.setVelocityX(direction * 500);
  }

  update() {
    if (this.x < -50 || this.x > 850) {
      this.setActive(false);
      this.setVisible(false);
      this.body!.enable = false;
    }
  }
}
```

## Movement Patterns

### Platformer Movement
```typescript
// Ground check
const onGround = this.body!.blocked.down;

// Jump with ground check
if (input.jump && onGround) {
  this.setVelocityY(-400);
}

// Coyote time (brief window after leaving ledge)
if (!onGround && this.coyoteTime > 0) {
  this.coyoteTime -= delta;
  if (input.jump && this.coyoteTime > 0) {
    this.setVelocityY(-400);
    this.coyoteTime = 0;
  }
}
```

### Top-Down Movement
```typescript
// No gravity
this.setVelocity(0, 0);

if (input.left) this.setVelocityX(-200);
else if (input.right) this.setVelocityX(200);

if (input.up) this.setVelocityY(-200);
else if (input.down) this.setVelocityY(200);

// Normalize diagonal movement
this.body!.velocity.normalize().scale(200);
```

## Matter.js Physics

### Configuration
```typescript
physics: {
  default: 'matter',
  matter: {
    gravity: { x: 0, y: 1 },
    debug: false,
  },
}
```

### Collision Groups
```typescript
const Category = {
  PLAYER: 0x0001,
  ENEMY: 0x0002,
  PLATFORM: 0x0004,
};

player.setCollisionCategory(Category.PLAYER);
player.setCollidesWith([Category.ENEMY, Category.PLATFORM]);
```

### Constraints
```typescript
// Distance constraint (rope/chain)
this.matter.add.constraint(bodyA, bodyB, 100, 0.5);

// Revolute constraint (hinge)
this.matter.add.revoluteConstraint(bodyA, bodyB, {
  pointA: { x: 0, y: 0 },
  pointB: { x: 0, y: 0 },
});
```

## Common Patterns

### One-Way Platforms
```typescript
this.physics.add.collider(player, oneWayPlatforms, null, (player, platform) => {
  // Only collide when falling
  return player.body!.velocity.y >= 0 &&
         player.y <= platform.y;
}, this);
```

### Knockback
```typescript
takeDamage(amount: number, source: Phaser.Physics.Arcade.Sprite) {
  this.health -= amount;

  // Knockback away from source
  const direction = this.x < source.x ? -1 : 1;
  this.setVelocityX(direction * 200);
  this.setVelocityY(-150);

  // Flash effect
  this.setTint(0xff0000);
  this.scene.time.delayedCall(100, () => this.clearTint());
}
```

### Moving Platforms
```typescript
const platform = this.physics.add.sprite(400, 400, 'platform');
platform.setImmovable(true);
platform.body!.allowGravity = false;

// Tween movement
this.tweens.add({
  targets: platform,
  x: 600,
  duration: 2000,
  yoyo: true,
  repeat: -1,
});
```