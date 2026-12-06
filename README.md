# DFlux

## A calm command center for university, work and engineering projects

DFlux is a native desktop productivity workspace for people who move between lectures, exams, work shifts, personal projects and technical research. It combines a daily dashboard with a USV timetable, reminders, project progress, Gmail triage, Codex usage, engineering tools and a fully configurable visual system.

The interface is designed to feel like a personal control room. Your most important information is visible immediately, while detailed views remain one click away.

[Download the latest release](https://github.com/andreiezlatan-crypto/dflux-releases/releases/latest) · [Browse the public releases repository](https://github.com/andreiezlatan-crypto/dflux-releases)

![DFlux dashboard](docs/screenshots/dashboard.png)

## What you can do with DFlux

### Plan your real day

- See the current time, local date, week parity and today’s agenda in one place.
- Import the USV timetable and respect even and odd weeks automatically.
- See only the classes scheduled for the selected day.
- Add exams, deadlines, recurring activities, work intervals and personal reminders.
- Receive a clear “what is next” status from the desktop widget.

### Keep projects moving

- Create projects with status, progress percentage, category and notes.
- Select a workspace folder and let DFlux create a dedicated project folder for new work.
- Track projects from the dashboard with progress bars and compact project cards.
- Open project folders directly from the application.

### Triage important email

- Connect Gmail through the application.
- Preview messages before deciding what to do with them.
- Surface important messages and course-related updates.
- Detect useful university notices such as timetable changes, make-up classes and course announcements.

### Understand Codex usage

- Read local Codex usage for the five-hour and weekly windows.
- Switch between compact bars, circular gauges and semi-circular gauges.
- Inspect usage by day for the last seven or thirty days.
- Use the dedicated Codex workspace for local terminal conversations.

![DFlux Formula 1 theme](docs/screenshots/formula-theme.png)

### Work with engineering material

- Browse engineering news and technical references.
- Open KiCad PCB files in an internal viewer for a quick inspection.
- Explore project material without leaving the DFlux workspace.
- Use the Formula 1 wind-tunnel scene as an interactive WebGL demonstration of airflow paths.

### Control the atmosphere around your desk

- Use the Lumini workspace for local TinyTuya lighting control.
- Edit segments, gradients, zones, brightness, saturation and effects.
- Save and apply scenes for focus, cinema, music or ambient work.
- Preview lighting changes before applying them to the controller.

![Lumini lighting studio](docs/screenshots/lighting.png)

## A visual system you can make yours

DFlux includes a live appearance studio with:

- dark and light themes;
- themed editions such as Formula 1, Spider-Man, Venom, God of War, Orbital and Synthwave;
- high-resolution wallpapers and curated wallpaper collections;
- configurable card material, opacity, blur, contrast and corner radius;
- multiple dashboard arrangements;
- widget visibility controls and desktop widget settings;
- a rotating Jarvis-style sphere with configurable motion and colour;
- reduced-motion support and keyboard-friendly controls.

![DFlux appearance studio](docs/screenshots/appearance-studio.png)

Every visual change can be previewed live before it is applied.

## Desktop widget

The widget can stay visible on the desktop and show the information you choose, including the next class or work interval, upcoming exams, urgent tasks, reminders, project progress, selected email notifications and local time.

## Privacy and data model

DFlux is local-first. Your profile, projects, settings and local activity data stay on the device. Network access is used only for features that need it, such as timetable refresh, Gmail, Codex usage refresh, engineering feeds, TinyTuya control and release checks.

The source code is maintained in a private repository. Public installers and release metadata are distributed through the separate public [DFlux Releases repository](https://github.com/andreiezlatan-crypto/dflux-releases).

## Downloads

| Platform | Package | Notes |
| --- | --- | --- |
| Windows 10/11 x64 | `.exe` installer | Includes automatic update support through GitHub Releases |
| macOS 12+ | Universal `.dmg` | Supports Apple Silicon and Intel; automatic installation requires Apple signing and notarization |

Download the current packages from the [latest release](https://github.com/andreiezlatan-crypto/dflux-releases/releases/latest).

## Development

```bash
npm ci
npm run build:formula
npm start
```

Run the end-to-end smoke suite with:

```bash
npx electron smoke.js --race-webgl
```

Build installers with `npm run dist:win` or `npm run dist:mac`. The release process, update feed configuration and signing notes are documented in [docs/releasing.md](docs/releasing.md).

## Credits and licensing

The Formula F226 model is by CarlosCG31 and is used under CC BY 4.0, with attribution included in the application and in [models/README.md](models/README.md). Wallpaper sources and attribution are documented in [wallpapers/SOURCES.md](wallpapers/SOURCES.md).

## Roadmap

- signed and notarized macOS distribution;
- automatic cross-device profile synchronization;
- richer Gmail notification rules;
- expanded engineering viewers and project file previews;
- more Lumini scenes and hardware adapters;
- native iOS companion for reminders and notifications.

## Repository structure

| Path | Purpose |
| --- | --- |
| `main.js`, `preload.js` | Electron shell and secure desktop bridge |
| `desktop.js`, `desktop.html` | Application navigation and main views |
| `*.css` | Glass, dashboard, theme and workspace styling |
| `models/` | Formula 3D assets and attribution |
| `wallpapers/` | Local wallpaper library and sources |
| `ios/` | Early iOS companion project |
| `docs/` | Release and distribution documentation |
