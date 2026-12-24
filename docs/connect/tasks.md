# Tasks

Alvie has its own task list, and can also bring in the tasks you keep elsewhere. Tasks from every source appear together on Overview, in the Focus card on Now, in briefings and in chat (including Telegram and WhatsApp), each marked with where it came from.

## Completing a task completes it where it came from

When you tick a task in Alvie (on Overview, on the Now card, or by telling Alvie "I've done the tyre" in chat or a message), Alvie completes it in the app it came from first, then in its own list. If that app refuses or cannot be reached, **nothing changes in Alvie either** and you see why, so the two never quietly disagree. Reopening a task works the same way.

| Source | Brought in | Completed there from Alvie | How |
|---|---|---|---|
| Alvie's own list | | | Built in |
| Todoist | Open tasks, every hour | Yes | Add a Todoist API token in Settings (Todoist: Settings, Integrations, Developer). A task finished in Todoist is marked done in Alvie at the next sync |
| Google Tasks | Open tasks from every list, every hour | Yes, and new tasks can be added there | Connect your Google account in Settings, Connections, Calendars (the main way in [Google Calendar](notes-bookmarks-and-calendars.md#4-google-calendar)), then turn on Google Tasks under **Task apps**. If you connected Google before Tasks was added, press Connect again so Google asks for the Tasks permission |
| Home Assistant to-do lists | Open items from the lists you pick, every hour | Yes, and new tasks can be added there | Connect Home Assistant, then tick the lists (Local To-do, Shopping List or any `todo.*` list) under **Task apps**. A list that cannot hold a due date gets the item without one |
| Apple Reminders | When your Shortcut sends them | **No** | Apple does not let other apps change Reminders. A Reminders task ticked in Alvie is done in Alvie only, and Alvie says so; tick it in Reminders too, or the next Shortcut run reopens it |
| CalDAV to-dos (VTODO) | Not supported | | Alvie reads CalDAV calendars only |

Under **Task apps** in Settings, choose where new tasks go: Alvie's own list (the default), Google Tasks or one of your Home Assistant lists. New tasks you add on Now, in chat or by message ("remind me to call the plumber on Friday") are created there. If that app refuses, the task is not added and Alvie says why.
