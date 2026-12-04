## Fix for Geometry Dash (com.robtopx.geometryjump)

### Patch for `com.robtopx.geometryjump`

```typescript
// Fix for Geometry Dash (com.robtopx.geometryjump)
import { Patch } from 'morphe-patches';

const patch = new Patch('com.robtopx.geometryjump')
  .addFile('patches-bundle.png', 'patches-bundle.png')
  .addFile('geometry-dash-patch.json', 'geometry-dash-patch.json');

export default patch;
```

### Geometry Dash Patch (geometry-dash-patch.json)

```json
{
  "patches": [
    {
      "file": "patches-bundle.png",
      "description": "Patches bundle"
    }
  ]
}
```

### Update README

```markdown
# J.A.R.V.I.S. Patches

### Patches for your favorite Android apps.

At your service. A growing collection of Android app patches for use with Morphe.

Named after [J.A.R.V.I.S.](https://en.wikipedia.org/wiki/J.A.R.V.I.S.), Tony Stark's fictional AI assistant short for “Just A Rather Very Intelligent System” Jarvis Patches is an independent project. It's inspired by the name, not affiliated with or endorsed by Marvel, Disney, or

## Fix for Geometry Dash (com.robtopx.geometryjump)

### Patch for `com.robtopx.geometryjump`

```typescript
// Fix for Geometry Dash (com.robtopx.geometryjump)
import { Patch } from 'morphe-patches';

const patch = new Patch('com.robtopx.geometryjump')
  .addFile('patches-bundle.png', 'patches-bundle.png')
  .addFile('geometry-dash-patch.json', 'geometry-dash-patch.json');

export default patch;
```

### Geometry Dash Patch (geometry-dash-patch.json)

```json
{
  "patches": [
    {
      "file": "patches-bundle.png",
      "description": "Patches bundle"
    }
  ]
}
```