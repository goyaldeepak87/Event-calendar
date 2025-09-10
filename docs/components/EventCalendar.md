# EventCalendar

The EventCalendar component renders a resource timeline calendar (via FullCalendar) with team members as resources and scheduled events. It includes built-in controls for view switching (Day/Week/Month), slot duration, and navigation, plus a responsive sidebar/drawer for job assignment.

- Module: `src/component/commonComp/EventCalendar.js`
- Default export: `EventCalendar` (internal function name `TeamSchedulerDashboard`)
- Public API: React component; currently no props are accepted. Behavior is configured internally.

## Features
- Resource timeline with team members
- Day/Week/Month views with custom toolbar
- Adjustable slot duration (30 min, 1 hour, 2 hours)
- Status filter (All/Active/Pending/Complete)
- Responsive resource column width
- Custom event rendering with status styles
- Event click handler displays client details
- Integrates `JobAssignment` as a sidebar/drawer

## Usage
Import and render the component in any page or component:

```jsx
import EventCalendar from '@/component/commonComp/EventCalendar';

export default function Page() {
  return <EventCalendar />;
}
```

This project already uses it on `app/page.js`.

## Behavior and Interactions
- View switching: Controlled via a dropdown that calls `calendarRef.current.getApi().changeView('resourceTimeline' + view)`. Supported: Day, Week, Month.
- Navigation: Prev/Today/Next buttons call the FullCalendar API (`prev`, `today`, `next`).
- Slot duration: Changes the `slotDuration` prop on FullCalendar (`00:30:00`, `01:00:00`, `02:00:00`).
- Status filter: Filters the internal `events` array by `extendedProps.status`.
- Event click: Displays an alert with client info from `extendedProps.client`.
- Responsive layout: Resource area width adjusts on resize; event heights adjust post-render for better row fit.

## Styling
- Tailwind CSS classes are used for layout and styling.
- Event status styles are defined in `eventContent` using small utility class strings.

## Data
Currently, both `resources` and `events` are defined inline within the component. To supply dynamic data, adapt the component to accept props or fetch data inside effects.

Example shape:
```ts
// resource
{ id: number|string, title: string, bgcolor?: string }

// event (subset)
{ id: string, resourceId: string|number, title: string, start: string, end: string, status: 'active'|'pending'|'complete', client?: { name: string, phone: string } }
```

## Extensibility
- To make the component reusable with external data, expose `resources`, `events`, and optional callbacks (`onEventClick`, `onViewChange`) as props.
- To customize the toolbar, lift state (e.g., `slotDuration`, `currentViewLabel`) to the parent and pass handlers down.

## Dependencies
- `@fullcalendar/react`, `@fullcalendar/resource-timeline`, `@fullcalendar/interaction`
- `dayjs` for date formatting
- `react-feather` icons
- Tailwind CSS

## Example: Embed with surrounding layout
```jsx
import EventCalendar from '@/component/commonComp/EventCalendar';

export default function Dashboard() {
  return (
    <main className="p-4">
      <h1 className="text-xl font-semibold mb-4">Team Scheduler</h1>
      <EventCalendar />
    </main>
  );
}
```