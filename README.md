# Race Timing Dashboard

A personal project: a timing dashboard for Formula 1 sessions, to follow one live or replay it afterwards, with a track map, session feed, and race analytics.

> The source code is private. This repository holds an overview and screenshots.
>
> Unofficial fan project, not affiliated with or endorsed by Formula 1, the FIA, or any team. F1, Formula 1, and related marks belong to their owners.

![Timing tower, track map, pit rejoin estimate, and session feed during a race replay](screenshots/timing.png)

## Features

- **Live and replay:** follow a session as it runs or scrub through a past one, with playback speed, safety car markers, keyboard controls, and links to a moment in the session.
- **Timing tower:** positions, tyres, gaps, best and last laps, sector and mini-sector times, track limits, and penalties.
- **Track map:** 2D with sector colours, pit lane, and track status, or 3D with circuit elevation and a chase camera.
- **Pit rejoin:** where each driver would come out after stopping now.
- **Session feed:** race control messages, flags, track limits, stewards, and team radio.
- **Telemetry:** car data per driver, and a two-lap comparison of time gap, speed, throttle, and brake.
- **Analytics:** race positions, gaps, pace, tyre strategies and degradation, pit stops, speed trap, qualifying, and weather.
- **Season:** a calendar with countdowns and calendar-file export, driver and team standings, and team-mate comparisons.
- **Settings and phone layout:** units, display and sound options, and a layout for small screens.

## Built with

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, three.js |
| Backend | Rust, Axum, Tokio |
| Data | PostgreSQL |
| Testing and tooling | Vitest, pnpm |

## Screenshots

### Lap comparison

![Two drivers' fastest laps compared by time gap, speed, throttle, and brake](screenshots/lap-comparison.png)

### Race positions

![Position of every driver on every lap, with pit stops and retirements](screenshots/race-positions.png)

### Tyre strategies

![Each driver's stints by tyre compound](screenshots/tyre-strategies.png)

### Tyre degradation

![Lap time against tyre age with a fitted line for each compound](screenshots/tyre-degradation.png)

### Phone

<img src="screenshots/phone.png" alt="Race replay on a phone" width="390">
