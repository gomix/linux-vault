Managing my Google Calendar with gws.

## Create 

```
%> gws calendar events insert \
>   --params '{"calendarId":"primary"}' \
>   --json '{
>     "summary": "Prueba gws",
>     "start": {"dateTime": "2026-11-20T15:00:00+01:00"},
>     "end":   {"dateTime": "2026-11-20T15:15:00+01:00"}
>   }'
Using keyring backend: keyring
{
  "created": "2026-11-19T14:02:08.000Z",
  "creator": {
    "email": "gizmo@example.com",
    "self": true
  },
  "end": {
    "dateTime": "2026-11-20T15:15:00+01:00",
    "timeZone": "Europe/Prague"
  },
  "etag": "\"3590193857868030\"",
  "eventType": "default",
  "htmlLink": "https://www.google.com/calendar/event?eid=N2FoNHUyb2x1cXM5NTltNTU4dTE2ODNoam8gZ2dvbWV6c2FAcmVkaGF0LmNvbQ",
  "iCalUID": "7ah4u2oluqs959m558u1683hjo@google.com",
  "id": "7ah4u2oluqs959m558u1683hjo",
  "kind": "calendar#event",
  "organizer": {
    "email": "gizmo@example.com",
    "self": true
  },
  "reminders": {
    "useDefault": true
  },
  "sequence": 0,
  "start": {
    "dateTime": "2026-11-20T15:00:00+01:00",
    "timeZone": "Europe/Prague"
  },
  "status": "confirmed",
  "summary": "Prueba gws",
  "updated": "2026-11-19T14:02:08.934Z"
}

```

## Get Events

```

```
