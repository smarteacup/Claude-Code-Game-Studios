# Phaser Audio Module

Last verified: 2026-03-22

## Loading Audio

```typescript
preload() {
  // Multiple formats for browser compatibility
  this.load.audio('bgm', ['assets/audio/bgm.ogg', 'assets/audio/bgm.mp3']);
  this.load.audio('jump', 'assets/audio/jump.ogg');
  this.load.audio('coin', 'assets/audio/coin.ogg');
}
```

## Playing Audio

### One-shot Sounds
```typescript
// Simple play
this.sound.play('jump');

// With config
this.sound.play('coin', {
  volume: 0.5,
  rate: 1.2,  // Pitch
  detune: 0,
});
```

### Background Music
```typescript
// Loop music
const bgm = this.sound.add('bgm', {
  loop: true,
  volume: 0.3,
});
bgm.play();

// Fade in
bgm.setVolume(0);
this.tweens.add({
  targets: bgm,
  volume: 0.3,
  duration: 1000,
});
```

## Audio Manager Pattern

```typescript
// src/audio/AudioManager.ts
import Phaser from 'phaser';
import { EventBus, Events } from '../core/EventBus';

export class AudioManager {
  private scene: Phaser.Scene;
  private music?: Phaser.Sound.BaseSound;
  private muted = false;
  private musicVolume = 0.3;
  private sfxVolume = 0.7;

  constructor(scene: Phaser.Scene) {
    this.scene = scene;

    // Wire events
    EventBus.on(Events.SFX_PLAY, this.playSFX, this);
    EventBus.on(Events.MUSIC_PLAY, this.playMusic, this);
    EventBus.on(Events.MUSIC_STOP, this.stopMusic, this);
  }

  playSFX(key: string, config?: Phaser.Types.Sound.SoundConfig) {
    if (this.muted) return;
    this.scene.sound.play(key, { volume: this.sfxVolume, ...config });
  }

  playMusic(key: string) {
    if (this.music) this.music.stop();
    this.music = this.scene.sound.add(key, {
      loop: true,
      volume: this.muted ? 0 : this.musicVolume,
    });
    this.music.play();
  }

  stopMusic() {
    if (this.music) {
      this.music.stop();
      this.music = undefined;
    }
  }

  toggleMute() {
    this.muted = !this.muted;
    if (this.music) {
      this.music.setVolume(this.muted ? 0 : this.musicVolume);
    }
    return this.muted;
  }

  setMusicVolume(volume: number) {
    this.musicVolume = volume;
    if (this.music && !this.muted) {
      this.music.setVolume(volume);
    }
  }

  destroy() {
    EventBus.off(Events.SFX_PLAY, this.playSFX, this);
    EventBus.off(Events.MUSIC_PLAY, this.playMusic, this);
    EventBus.off(Events.MUSIC_STOP, this.stopMusic, this);
    this.stopMusic();
  }
}
```

## Mute Toggle (Required)

Every game MUST have a mute toggle:

```typescript
// UI button
const muteBtn = this.add.text(750, 16, '🔊', { fontSize: '32px' });
muteBtn.setInteractive();

muteBtn.on('pointerdown', () => {
  const muted = audioManager.toggleMute();
  muteBtn.setText(muted ? '🔇' : '🔊');
});
```

## Audio Sprites

For multiple short sounds in one file:

```typescript
preload() {
  this.load.audioSprite('sfx', 'assets/audio/sfx.json', [
    'assets/audio/sfx.ogg',
    'assets/audio/sfx.mp3',
  ]);
}

// Play specific sound from sprite
this.sound.playAudioSprite('sfx', 'jump');
this.sound.playAudioSprite('sfx', 'coin');
```

## Browser Audio Policy

Browsers require user interaction before playing audio:

```typescript
// In Boot or first interactive scene
this.input.once('pointerdown', () => {
  // Audio context unlocked
  this.sound.unlock();
  EventBus.emit(Events.AUDIO_INIT);
});
```

## Web Audio API (Advanced)

For custom audio synthesis:

```typescript
// Access Web Audio context
const context = this.sound.context;

// Create oscillator
const oscillator = context.createOscillator();
const gain = context.createGain();

oscillator.connect(gain);
gain.connect(context.destination);

oscillator.frequency.value = 440; // A4
gain.gain.value = 0.3;

oscillator.start();
oscillator.stop(context.currentTime + 0.5);
```

## Audio Events

```typescript
// Sound events
sound.on('play', () => console.log('Started'));
sound.on('complete', () => console.log('Finished'));
sound.on('loop', () => console.log('Looped'));

// Global sound manager events
this.sound.on('mute', (mute: boolean) => console.log('Muted:', mute));
this.sound.on('volume', (volume: number) => console.log('Volume:', volume));
```

## Best Practices

- Use `.ogg` format with `.mp3` fallback
- Keep music volume lower than SFX (0.3 vs 0.7)
- Always provide mute toggle
- Use audio sprites for many short sounds
- Test audio unlock flow on mobile
- Clean up audio in scene shutdown

## Performance Notes

- Limit concurrent audio plays
- Use `singleInstance: true` for overlapping sounds
- Consider pooling frequently played sounds
- Mobile: reduce audio complexity for performance