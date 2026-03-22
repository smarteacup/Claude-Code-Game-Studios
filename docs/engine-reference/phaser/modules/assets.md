# Phaser Assets Module

Last verified: 2026-03-22

## Texture Atlases

### Creating Atlases
Use TexturePacker or free-tex-packer-cli:

```bash
# TexturePacker GUI or CLI
texturepacker --format phaser --data atlas.json --sheet atlas.png sprites/

# free-tex-packer-cli
free-tex-packer-cli -i sprites/ -o assets/ -n atlas -f phaser
```

### Loading Atlases
```typescript
preload() {
  // JSON Hash format (recommended)
  this.load.atlas('sprites', 'assets/sprites.png', 'assets/sprites.json');

  // JSON Array format
  this.load.atlas('sprites', 'assets/sprites.png', 'assets/sprites-array.json');
}
```

### Using Atlas Frames
```typescript
// Static sprite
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

## Spritesheets

### Basic Loading
```typescript
preload() {
  this.load.spritesheet('player', 'assets/player.png', {
    frameWidth: 32,
    frameHeight: 48,
  });
}
```

### With Spacing (Gaps Between Frames)
```typescript
this.load.spritesheet('ui-wood', 'assets/wood.png', {
  frameWidth: 144,
  frameHeight: 144,
  spacing: 8,  // Gap between frames
});
```

### With Margin (Padding Around Sheet)
```typescript
this.load.spritesheet('icons', 'assets/icons.png', {
  frameWidth: 32,
  frameHeight: 32,
  margin: 4,   // Padding around entire sheet
  spacing: 2,  // Gap between frames
});
```

### Frame Dimension Formula
```
imageWidth = (frameWidth × cols) + (spacing × (cols - 1)) + (margin × 2)
imageHeight = (frameHeight × rows) + (spacing × (rows - 1)) + (margin × 2)
```

## Asset Inspection Protocol

Always measure assets before writing loader code:

1. Open asset file in image viewer/editor
2. Note total dimensions
3. Count rows and columns
4. Measure one frame's actual size
5. Check for gaps between frames (spacing value)
6. Check for padding around edges (margin value)
7. Calculate and verify dimensions

### Red Flags
- Image dimension doesn't divide evenly
- Calculated frame size has decimals
- Visible gaps between content frames

## Nine-Slice UI Panels

### Frame Layout (3×3 Grid)
```
[0] [1] [2]   Top row (corners 0,2 don't scale)
[3] [4] [5]   Middle row (3,5 stretch vertically)
[6] [7] [8]   Bottom row (corners 6,8 don't scale)
```
- Frames 1, 4, 7 stretch horizontally
- Frames 3, 4, 5 stretch vertically
- Frame 4 stretches both axes
- Corners (0, 2, 6, 8) never scale

### Manual Assembly
```typescript
showNineSlicePanel(key: string, frameSize: number, width: number, height: number, bgColor: number) {
  const container = this.add.container(x, y);
  const cornerInset = frameSize * 0.3;
  const overlap = frameSize * 0.5;

  // 1. Solid background
  container.add(this.add.rectangle(0, 0, width, height, bgColor));

  // 2. Center fill
  const center = this.add.image(0, 0, key, 4);
  center.setDisplaySize(width + overlap, height + overlap);
  container.add(center);

  // 3. Edges (stretched)
  // Top edge
  const top = this.add.image(0, -height / 2 + cornerInset, key, 1);
  top.setDisplaySize(width + overlap, frameSize);
  container.add(top);

  // ... similar for bottom, left, right edges

  // 4. Corners (not scaled)
  container.add(this.add.image(-width / 2 + cornerInset, -height / 2 + cornerInset, key, 0));
  // ... other corners

  return container;
}
```

### Asset-Specific Config
```typescript
const UI_PANEL_CONFIG = {
  'paper-regular': { frameSize: 106, spacing: 0, cornerInset: 0.28, overlap: 55, bgColor: 0xF5E6C8 },
  'wood-table': { frameSize: 144, spacing: 8, cornerInset: 0.35, overlap: 80, bgColor: 0x8B5A2B },
};
```

## Loading Screen

```typescript
preload() {
  const width = this.cameras.main.width;
  const height = this.cameras.main.height;

  // Progress bar
  const progressBar = this.add.rectangle(width / 2, height / 2, 0, 30, 0xffffff);
  const progressBox = this.add.rectangle(width / 2, height / 2, 320, 40, 0x222222);

  // Loading text
  const loadingText = this.add.text(width / 2, height / 2 - 50, 'Loading...', {
    fontSize: '20px',
  }).setOrigin(0.5);

  // Percent text
  const percentText = this.add.text(width / 2, height / 2, '0%', {
    fontSize: '18px',
  }).setOrigin(0.5);

  // Events
  this.load.on('progress', (value: number) => {
    progressBar.width = 300 * value;
    percentText.setText(`${Math.round(value * 100)}%`);
  });

  this.load.on('complete', () => {
    progressBar.destroy();
    progressBox.destroy();
    loadingText.destroy();
    percentText.destroy();
  });

  // Load assets
  this.load.atlas('sprites', 'assets/sprites.png', 'assets/sprites.json');
}
```

## Common Pitfalls

### Wrong Frame Dimensions
**Problem**: Corrupted/shifted frames
**Solution**: Measure asset and calculate with spacing/margin

### Missing Spacing
**Problem**: First frame correct, subsequent frames offset
**Solution**: Add `spacing: N` to config

### Wrong Background Color (Nine-Slice)
**Problem**: Different color showing through transparent edges
**Solution**: Sample color from center frame, use matching bgColor

### Internal Padding ("Side Bars")
**Problem**: Opaque bands inside edges from transparent padding in art
**Solution**: Build panels from trimmed slices based on effective content bounds

### Assuming Similar Assets Are Identical
**Problem**: Different assets have different layouts
**Solution**: Inspect each asset individually, create asset-specific configs

## Asset Documentation Template

```typescript
/**
 * UI Panel Assets
 * Regular Paper: 320×320, 3×3 grid, 106px frames, no spacing
 * Wood Table:    448×448, 3×3 grid, 144px frames, 8px spacing
 *
 * Nine-slice layout:
 *   [0][1][2]  corners=0,2,6,8 (don't scale)
 *   [3][4][5]  edges=1,3,5,7 (stretch one axis)
 *   [6][7][8]  center=4 (scales both axes)
 */
```