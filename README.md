## Fix for issue 553

### USB Audio Player PRO

```typescript
// Fix for issue 553
// Add a new setting to the app to enable/disable USB audio output
// ...

// Update the settings screen to include the new setting
// ...

// Update the audio output settings to use the new setting
// ...
```

### Example code

```typescript
// Add a new setting to the app to enable/disable USB audio output
const settings = {
  // ...
  usbAudioEnabled: false,
  // ...
};

// Update the audio output settings to use the new setting
function updateAudioOutput() {
  // ...
  if (settings.usbAudioEnabled) {
    // Use USB audio output
  } else {
    // Use default audio output
  }
  // ...
}
```

### Commit message

`fix: add setting to enable/disable USB audio output in USB Audio Player PRO`

### API documentation

```typescript
/**
 * Enable or disable USB audio output.
 *
 * @param {boolean} enabled - Whether to enable or disable USB audio output.
 */
function setUsbAudioEnabled(enabled: boolean) {
  settings.usbAudioEnabled = enabled;
}
```