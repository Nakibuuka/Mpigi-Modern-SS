# School Management System – Online / Production Ready

A complete **web-based Secondary School Management System**.  
Single Python process, **zero external dependencies**, ready to host on any VPS, Docker host, Render, Railway, Fly.io, or similar platform.

## Features

- Dashboard with key statistics
- Students, Teachers, Non-teaching Staff management
- Classes & Subjects
- Marks entry (Activity I / II / III)
- Report cards generation (PDF)
- Attendance
- School Fees collection & tracking
- Salary / payments for teachers & staff
- Role-based access: **Admin**, **Head Teacher**, **Bursar**, **DOS**, **Teacher**
- Internal chat / messaging
- Backup & restore
- Settings (school name, motto, grading scale, fee structure, etc.)
- **System Upgrade** – Admin uploads a new ZIP package; updates and new features are applied automatically while school data is preserved

Data is stored in a single JSON file (`data/database.json`) so the whole system is portable.

---

## Quick Start (Local)

```bash
# Python 3.8+ required (no pip packages needed)
python3 server.py
```

Open: **http://localhost:3000**

### Default Login Accounts

| Username  | Password   | Role              |
|-----------|------------|-------------------|
| admin     | admin123   | Administrator     |
| head      | head123    | Head Teacher      |
| bursar    | bursar123  | Bursar            |
| dos       | dos123     | Director of Studies |
| teacher1  | teach123   | Teacher           |

**Important:** Change these passwords immediately after first login (Accounts section).

---

## Production / Online Hosting

### 1. Docker (Recommended)

```bash
# Build and run
docker compose up -d --build

# Or without compose
docker build -t school-sms .
docker run -d -p 3000:3000 -v $(pwd)/data:/app/data --name school-sms school-sms
```

The `data` volume keeps your database and backups persistent.

### 2. Any Linux VPS (Ubuntu/Debian)

```bash
# Install Python if needed
sudo apt update && sudo apt install -y python3

# Copy the project folder to the server
cd school-sms-online
python3 server.py
```

For a permanent service use **systemd** or **supervisor**, or put it behind **Nginx** + **systemd**.

Example systemd unit (`/etc/systemd/system/school-sms.service`):

```ini
[Unit]
Description=School Management System
After=network.target

[Service]
Type=simple
User=www-data
WorkingDirectory=/opt/school-sms-online
Environment=PORT=3000
ExecStart=/usr/bin/python3 server.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Then:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now school-sms
```

### 3. Render / Railway / Fly.io / Heroku-style platforms

- Connect the repository (or upload the zip).
- Set **Start Command**: `python server.py`
- Set environment variable `PORT` (most platforms inject it automatically).
- Enable a **persistent disk** / volume mounted at `/app/data` (or the path you choose) so `database.json` survives restarts.
- Python version: 3.11 or 3.12 (see `runtime.txt`).

### 4. Node.js alternative

If you prefer Node:

```bash
node server.js
```

Same API and data file. No npm packages required.

---

## Environment Variables

| Variable | Default | Description          |
|----------|---------|----------------------|
| `PORT`   | `3000`  | Port the server listens on |

Example:

```bash
PORT=8080 python3 server.py
```

---

## Data & Backups

- Live database: `data/database.json`
- Automatic / manual backups: `data/backups/`
- Use the **Backup** page inside the app to create and download backups.

On ephemeral platforms (free Render/Railway instances without a volume) the database will reset on every deploy/restart. Always attach a persistent volume for production use.

---

## System Upgrade (Admin)

Administrators can upgrade the running system without reinstalling:

1. Log in as **admin**.
2. Open **Settings**.
3. Scroll to **System Upgrade**.
4. Select the new release ZIP (the full project package) and click **Upload & Upgrade**.

The server extracts the package, overwrites application files (`index.html`, `js/`, `css/`, `server.py` / `server.js`, etc.), and **never touches** the `data/` folder. After a successful upgrade, reload the browser to load the new frontend.

---

## Security Notes for Online Deployment

1. Change all default passwords immediately.
2. Put the app behind HTTPS (Nginx + Let’s Encrypt, or the platform’s SSL).
3. Restrict access with a firewall or VPN if the school does not need public internet access.
4. The current API does not implement JWT/session tokens – authentication is handled client-side. For high-security environments consider adding server-side session checks.
5. Regularly download backups from the app.

---

## File Structure

```
school-sms-online/
├── index.html          # Frontend
├── server.py           # Python backend (recommended)
├── server.js           # Node.js alternative backend
├── css/                # Styles
├── js/                 # Frontend modules
├── data/
│   ├── database.json   # Shared database
│   └── backups/        # Backup files
├── Dockerfile
├── docker-compose.yml
├── Procfile
├── requirements.txt
├── runtime.txt
└── README.md
```

---

## Support / Customisation

The system is fully self-contained. You can edit school name, motto, grading scale, fee structure, etc. from the **Settings** page after logging in as Admin.

Enjoy managing your school online!
