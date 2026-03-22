# Phaser Tilemaps Module

Last verified: 2026-03-22

## Tiled Setup

### Recommended Layer Structure
In Tiled, organize layers from top to bottom:

| Layer | Purpose |
|-------|---------|
| Foreground | Renders above player |
| Objects | Spawn points, triggers |
| Player | Reference layer (not exported) |
| Enemies | Object layer |
| Collectibles | Object layer |
| Ground | Collision layer |
| Background | Decoration |

### Tileset Best Practices
- Use embedded tilesets
- Consistent tile size (16x16, 32x32, or 64x64)
- Add custom properties for collision, damage, etc.
- Use tile collision editor for precise hitboxes

## Loading Tilemaps

### JSON Format
```typescript
preload() {
  this.load.tilemapTiledJSON('level1', 'assets/tilemaps/level1.json');
  this.load.image('tiles', 'assets/tilesets/tileset.png');
}
```

### With Margins/Spacing
```typescript
const tileset = map.addTilesetImage('my-tiles', 'tiles', 32, 32, 1, 2);
// Parameters: name, key, tileWidth, tileHeight, margin, spacing
```

## Creating the Map

### Basic Setup
```typescript
create() {
  const map = this.make.tilemap({ key: 'level1' });
  const tileset = map.addTilesetImage('tileset-name-in-tiled', 'tiles');

  const bgLayer = map.createLayer('Background', tileset, 0, 0);
  const groundLayer = map.createLayer('Ground', tileset, 0, 0);
  const fgLayer = map.createLayer('Foreground', tileset, 0, 0);

  // Render above player
  fgLayer.setDepth(10);
}
```

### Multiple Tilesets
```typescript
const terrainTileset = map.addTilesetImage('terrain', 'terrain-img');
const propsTileset = map.addTilesetImage('props', 'props-img');

const groundLayer = map.createLayer('Ground', [terrainTileset, propsTileset]);
```

## Collision Setup

### By Tile Index
```typescript
groundLayer.setCollision(1);                      // Single tile
groundLayer.setCollision([1, 2, 3, 4, 5]);        // Multiple tiles
groundLayer.setCollisionBetween(1, 100);          // Range
groundLayer.setCollisionByExclusion([-1]);        // All except -1 (empty)
```

### By Custom Property
```typescript
// Set "collides: true" property in Tiled
groundLayer.setCollisionByProperty({ collides: true });
groundLayer.setCollisionByProperty({ solid: true, type: 'wall' });
```

### Physics Collider
```typescript
this.physics.add.collider(player, groundLayer);
this.physics.add.collider(player, hazardLayer, onHazardHit, null, this);

function onHazardHit(player: Phaser.Physics.Arcade.Sprite, tile: Phaser.Tilemaps.Tile) {
  console.log('Hit hazard at', tile.x, tile.y);
  player.takeDamage(10);
}
```

## Object Layers

### Reading Objects
```typescript
const objectLayer = map.getObjectLayer('Objects');
const objects = objectLayer.objects;

objects.forEach(obj => {
  console.log(obj.name, obj.x, obj.y, obj.properties);
});

// Find specific object
const spawnPoint = map.findObject('Objects', obj => obj.name === 'spawn');

// Filter by type
const enemies = map.filterObjects('Objects', obj => obj.type === 'enemy');
```

### Creating Sprites from Objects
```typescript
// Simple creation
const coins = map.createFromObjects('Collectibles', {
  name: 'coin',
  key: 'coin',
});

// With physics
this.physics.world.enable(coins);
coins.forEach(coin => {
  coin.body!.setAllowGravity(false);
});

// With custom class
const enemies = map.createFromObjects('Enemies', {
  name: 'goblin',
  classType: Goblin,
});
```

### Custom Properties Helper
```typescript
function getProperty(obj: Phaser.Types.Tilemaps.TiledObject, name: string): any {
  const prop = obj.properties?.find(p => p.name === name);
  return prop ? prop.value : undefined;
}

// Usage
const health = getProperty(enemyObj, 'health') || 100;
const damage = getProperty(enemyObj, 'damage') || 10;
```

## Tile Manipulation

### Get/Set Tiles
```typescript
// Get tile at world position
const tile = groundLayer.getTileAtWorldXY(pointer.x, pointer.y);

// Get tile at tile position
const tile = groundLayer.getTileAt(tileX, tileY);

// Place tile
groundLayer.putTileAt(tileIndex, tileX, tileY);

// Remove tile
groundLayer.removeTileAt(tileX, tileY);

// Replace tiles
groundLayer.replaceByIndex(oldIndex, newIndex);
```

### Tile Properties
```typescript
tile.index        // Tile ID
tile.x, tile.y    // Tile coordinates
tile.pixelX       // World position
tile.properties   // Custom properties
tile.collides     // Collision flag
```

### Iterate Tiles
```typescript
groundLayer.forEachTile(tile => {
  if (tile.index === 77) { // Spike tile
    const spike = this.add.sprite(tile.getCenterX(), tile.getCenterY(), 'spike');
    groundLayer.removeTileAt(tile.x, tile.y);
  }
});
```

## Camera and World Bounds

```typescript
// Set world bounds to map size
this.physics.world.setBounds(0, 0, map.widthInPixels, map.heightInPixels);

// Camera bounds
this.cameras.main.setBounds(0, 0, map.widthInPixels, map.heightInPixels);

// Follow player with smoothing
this.cameras.main.startFollow(player, true, 0.1, 0.1);

// Dead zone (camera doesn't move in center area)
this.cameras.main.setDeadzone(200, 100);
```

## Advanced Techniques

### Parallax Scrolling
```typescript
skyLayer.setScrollFactor(0);      // Fixed (doesn't scroll)
cloudsLayer.setScrollFactor(0.2); // Slow scroll
mountainsLayer.setScrollFactor(0.5);
groundLayer.setScrollFactor(1);   // Normal scroll
```

### Animated Tiles (Manual)
```typescript
this.time.addEvent({
  delay: 200,
  callback: () => {
    waterLayer.forEachTile(tile => {
      if (tile.index >= 10 && tile.index <= 13) {
        tile.index = 10 + ((tile.index - 10 + 1) % 4);
      }
    });
  },
  loop: true,
});
```

### Procedural Tilemap
```typescript
const map = this.make.tilemap({
  tileWidth: 32,
  tileHeight: 32,
  width: 100,
  height: 50,
});

const tileset = map.addTilesetImage('tiles');
const layer = map.createBlankLayer('Ground', tileset);

// Generate terrain
for (let x = 0; x < map.width; x++) {
  for (let y = 0; y < map.height; y++) {
    if (y === map.height - 1) {
      layer.putTileAt(1, x, y); // Ground
    } else if (Math.random() < 0.1) {
      layer.putTileAt(2, x, y); // Decoration
    }
  }
}

layer.setCollision([1]);
```

## Debugging

### Render Tile Coordinates
```typescript
groundLayer.forEachTile(tile => {
  if (tile.index !== -1) {
    this.add.text(tile.pixelX, tile.pixelY, `${tile.x},${tile.y}`, {
      fontSize: '10px',
    }).setOrigin(0);
  }
});
```

### Debug Collision
```typescript
const debugGraphics = this.add.graphics();
groundLayer.renderDebug(debugGraphics, {
  tileColor: null,
  collidingTileColor: new Phaser.Display.Color(255, 0, 0, 100),
  faceColor: new Phaser.Display.Color(0, 255, 0, 255),
});
```