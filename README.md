<div align="center">

<img src="public/icon-192.png" alt="Smart Shift logo" width="96" height="96">

# Smart Shift

**A personal shift calendar for one person. Plan your shifts, add notes and photos, and see your hours at a glance.**

![Node.js 20](https://img.shields.io/badge/Node.js-20-339933?logo=nodedotjs&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![ZimaOS / CasaOS](https://img.shields.io/badge/ZimaOS%20%2F%20CasaOS-ready-4c8bf5)

</div>

---

## Overview

Smart Shift is a self-hosted calendar for people who work in shifts. You define your own shift types, put them on the calendar, attach notes and photos to any day, and let the app add up your shifts and hours.

It is built for a single user: there is one profile and one password, and all data stays on your own server.

## Screenshots

### Computer

| Calendar | Summary |
| :---: | :---: |
| ![Calendar view on a computer, with the selected day on the right](docs/screenshots/calendar.png) | ![Summary of shifts and hours](docs/screenshots/summary.png) |

| Shift types | Login |
| :---: | :---: |
| ![Shift types](docs/screenshots/shifts.png) | ![Login](docs/screenshots/login.png) |

### Phone

<img src="docs/screenshots/phone.png" alt="Calendar view on a phone, with the selected day below the calendar" width="320">

> The screenshots show invented sample data created for this documentation.

## Features

- Month and week views of your calendar.
- A dark blue design with see-through cards.
- On a computer there is an icon bar on the left, the calendar in the middle, and a column on the right with the month and week controls and the details of the selected day. On a phone everything is stacked: the controls sit above the calendar, the day details sit below it, and you move between pages with the bar at the bottom.
- A greeting with your first name and the shift you have today. The app opens with today already selected.
- Today is marked with a blue tint. A day that has a shift gets its number in your profile colour, and a day with a note shows a small speech bubble.
- On a phone the month in the controls is shortened to three letters, like DEC.
- Smooth scrolling with the mouse wheel on a computer.
- Your own shift types, each with a name, start and end time and a colour. A shift type can be marked as a day off.
- Put a shift on any day, and see it as a coloured label on the calendar.
- Day notes with text and photos.
- A summary of how many shifts you worked and how many hours, split by shift type, with a chart.
- Export your shifts to a CSV file.
- A profile with your name, job title, colour and the first day of the week.
- Password protection, with the password set on first visit or fixed through an environment variable.
- Full backup and restore as a single file. Photos are included in the backup.
- Automatic backups, every 5 days by default, with the 3 most recent copies kept on the server.
- Installable as a web app (manifest and service worker included).

## How it works

```mermaid
flowchart LR
    Browser["Browser<br/>calendar interface"] -->|"password login (30 day session)"| Server["Express server<br/>port 3000"]
    Server --> Weeks[("data/weeks/<br/>one file per week")]
    Server --> Meta[("data/meta.json<br/>profile, shift types, backup settings")]
    Server --> Photos[("data/photos/<br/>day note photos")]
    Server --> Auth[("data/auth.json<br/>password hash")]
    Timer["Auto-backup timer"] --> Backups[("data/backups/<br/>3 rotating copies")]
    Server --- Timer
```

## Project structure

```text
smart-shift/
├── server.js                  Express server, API and backups
├── Dockerfile
├── .dockerignore
├── package.json               Dependencies and start script
├── package-lock.json
├── Smart Shift compose.yml    Docker Compose file for ZimaOS / CasaOS
├── dashboard icon.txt         Link to an icon you can use on your dashboard
├── public/                    Web interface
│   ├── index.html             The calendar application
│   ├── login.html             Login and first-run password page
│   ├── manifest.webmanifest   Web app manifest
│   ├── sw.js                  Service worker
│   ├── fonts.css              Local font definitions
│   ├── fonts/                 Bundled font files
│   └── icon.png, icon-192.png, icon-512.png, icon-maskable-512.png
└── docs/
    └── screenshots/           Images used in this README
```

## Installation on ZimaOS or CasaOS

The app comes as a ready-made Docker image, `mrshadow00/smart-shift-single-user:latest`. You don't need to copy any app files to the server.

### 1. Add the app

Import `Smart Shift compose.yml` as a custom app (or run `docker compose -f "Smart Shift compose.yml" up -d`). Check the settings in the file first, such as the time zone or passwords. Your data is stored in `/DATA/AppData/smart-shift/data`.

### 2. Open it

Open the app's port in your browser and finish the first-run setup.

### Updating

Use the app's check for update option, or run `docker compose -f "Smart Shift compose.yml" pull` followed by `docker compose -f "Smart Shift compose.yml" up -d`. The data folder is kept.

## Configuration

| Variable | Default in compose | Description |
| --- | --- | --- |
| `APP_PASSWORD` | empty | If set, this password is used for the interface. If empty, you create the password in the browser on first visit. |
| `PORT` | `3000` | Port inside the container. The compose file publishes it on host port `3300`. It is not listed in the compose file, because the default is already correct. |

The data folder is always the `data` folder inside the application folder.

Your name, job title, colour, first day of the week and the shift types are set inside the app, under **Shifts** and **Profile**.

## Usage

1. Open **Shifts** and create your shift types, for example Morning, Evening, Night and Day off.
2. Open **Calendar**, tap a day and pick the shift you work. The details of the day show up on the right on a computer and under the calendar on a phone.
3. Open a day to add a note or a photo.
4. Open **Summary** to see your totals, and use **Export to CSV** to download them.
5. Open **Profile** to change your details or password, download or restore a backup, and set how often automatic backups run.

## Data and backups

All data is stored in `/DATA/AppData/smart-shift/data`. There are three ways to protect it:

- **Automatic backups:** the app saves a full backup every 5 days by default, keeps the 3 most recent in `data/backups`, and you can change the interval or turn it off in **Profile**.
- **Manual backup:** use **Download backup** in **Profile** to get a file with all shifts, notes and photos.
- **Restore:** use **Restore from backup** in **Profile** with either a downloaded file or one of the automatic backups.

Automatic backups are stored on the same server as the data. Copy a backup file somewhere else from time to time.

## Security notes

- Use a strong password. The app holds personal information and photos.
- The API has built-in rate limiting.
- If you expose the app outside your home network, put it behind HTTPS, for example with a reverse proxy.

## Run without Docker

You need Node.js 20 or newer.

```bash
npm install --omit=dev
PORT=3000 node server.js
```

Open `http://localhost:3000`. Data is stored in a `data` folder inside the project.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| A photo fails to upload | Photo uploads are limited in size and in how often they can be sent. Try a smaller photo or wait a moment. |
| The port is already in use | Another app uses `3300`. Change the first number in the `ports` entry. |
