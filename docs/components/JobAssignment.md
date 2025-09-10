# JobAssignment

The JobAssignment component displays a list of jobs with an "Assign" action. It can render as a fixed sidebar or as a slide-in drawer (overlay) on smaller screens.

- Module: `src/component/commonComp/JobAssignment.js`
- Default export: `JobAssignment`

## Props
- isDrawer: `boolean` (default: `false`)
  - When `true`, renders as a slide-in drawer with a backdrop overlay.
- onClose: `() => void` (optional)
  - Called when the drawer requests to close (overlay click, Escape key, or close button). Ignored when `isDrawer` is `false`.

## Usage
### Sidebar (desktop)
```jsx
import JobAssignment from '@/component/commonComp/JobAssignment';

export default function SidebarExample() {
  return (
    <div className="flex">
      <div className="flex-1">/* main content */</div>
      <JobAssignment />
    </div>
  );
}
```

### Drawer (mobile)
```jsx
'use client';
import { useState } from 'react';
import JobAssignment from '@/component/commonComp/JobAssignment';

export default function DrawerExample() {
  const [open, setOpen] = useState(false);
  return (
    <>
      <button onClick={() => setOpen(true)}>Open Jobs</button>
      {open && (
        <JobAssignment isDrawer onClose={() => setOpen(false)} />
      )}
    </>
  );
}
```

## Behavior
- Smooth slide-in/out animations when `isDrawer` is true.
- ESC key closes the drawer if `onClose` is provided.
- Internal sample `jobs` data is rendered; adapt to fetch or accept as props if needed.

## Styling
- Tailwind CSS utility classes.
- Uses `clsx` to compose classes conditionally.

## Extensibility
- To wire up real assignment actions, attach handlers to the "Assign" button and lift state to the parent.
- Optionally accept a `jobs` prop to supply data, and render callbacks for customization.