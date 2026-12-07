# QR Attendance System

A student attendance system that uses a QR code which changes every minute, so students must be present to scan it. Attendance data is stored locally in CSV files, with no external services.

## Features

- QR code displayed on a screen, refreshed every minute
- Students scan the code, then enter their ID and full name to be marked present
- Student list with IDs loaded from a CSV file
- Attendance report: how many times each student attended and was absent
- Data stays on your own machine

## Tech Stack

- Node.js
- HTML, CSS, JavaScript
- CSV files for storage

## Screenshots

![Student page](screenshots/student-page.png)
![QR screen](screenshots/qr-screen.png)

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Elkhodare/qr-attendance-system.git
   cd qr-attendance-system
   ```
2. Add your students list in `[students.csv]` (columns: `[id, name]`).
3. Start the server:
   ```bash
   node [server.js]
   ```
4. Open `http://localhost:[3000]` in your browser.

## Project Structure

```
[adjust to your real files]
├── server.js
├── students.csv
├── attendance.csv
└── public/
```

## Author

Omar Elkhodary: [LinkedIn](https://www.linkedin.com/in/omar-elkhodary-68062b428/)
