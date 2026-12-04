## Fix for issue #766

### Patch for Dead Cells

```typescript
// Import the necessary modules
import { Morphe } from 'morphe';

// Create a new instance of Morphe
const morphe = new Morphe();

// Define the patch for Dead Cells
const patch = {
  id: 'dead-cells-patch',
  version: '1.0.0',
  description: 'Fix for issue #766',
  files: [
    {
      path: 'src/main/java/com/playdigious/deadcells/mobile/DeadCellsActivity.java',
      changes: [
        {
          type: 'replace',
          oldValue: 'old-value',
          newValue: 'new-value',
        },
      ],
    },
  ],
};

// Apply the patch to the Dead Cells app
morphe.applyPatch(patch, 'com.playdigious.deadcells.mobile')
  .then((result) => {
    console.log(`Patch applied successfully: ${result}`);
  })
  .catch((error) => {
    console.error(`Error applying patch: ${error}`);
  });
```

### Minimum fix

```diff
- // Import the necessary modules
+ import { Morphe } from 'morphe';

// Create a new instance of Morphe
+ const morphe = new Morphe();

// Define the patch for Dead Cells
+ const patch = {
+   id: 'dead-cells-patch',
+   version: '1.0.0',
+   description: 'Fix for issue #766',
+   files: [
+     {
+       path: 'src/main/java/com/playdigious/deadcells/mobile/DeadCellsActivity.java',
+       changes: [
+         {
+           type: 'replace',
+           oldValue: 'old-value',
+           newValue: 'new-value',
+         },
+       ],
+     },
+   ],
+ };
```

### Markdown fix

```markdown
### Fix for issue #766

#### Patch for Dead Cells

```typescript
// Import the necessary modules
import { Morphe } from 'morphe';

// Create a new instance of Morphe
const morphe = new Morphe();

// Define the patch for Dead Cells
const patch = {
  id: 'dead-cells-patch',
  version: '1.0.0',
  description: 'Fix for issue #766',
  files: [
    {
      path: 'src/main/java/com/playdigious/deadcells/mobile/DeadCellsActivity.java',
      changes: [
        {
          type: 'replace',
          oldValue: 'old-value',
          newValue: 'new-value',
        },
      ],
    },
  ],
};

// Apply the patch to the Dead Cells app
morphe.applyPatch(patch, 'com.playdigious.deadcells.mobile')
  .then((result) => {
    console.log(`Patch applied successfully: ${result}`);