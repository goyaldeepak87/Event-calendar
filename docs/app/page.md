# `app/page.js`

The default route (`/`) for the application. It renders the `EventCalendar` component.

- Default export: `page()` (React component)

## Implementation
```jsx
import EventCalendar from '@/component/commonComp/EventCalendar';

export default function page() {
  return (
    <div>
      <EventCalendar />
    </div>
  );
}
```

## Usage
This route is auto-wired by Next.js. Navigate to `/` to view the calendar UI.