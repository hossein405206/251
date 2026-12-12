# Project 251 — Cloud Android Emulator

This folder contains the first deployment scaffold for a browser-accessible Android emulator.

## Important hosting limitation

GitHub repositories, GitHub Pages, GitHub Actions, and free GitHub Codespaces do **not** provide a guaranteed always-on Android emulator. Actions jobs are temporary, and Codespaces can stop after inactivity or when usage limits are reached. This project therefore keeps source code and configuration in GitHub while the emulator itself must run on a separate host that permits long-running Docker containers.

Do not use a GitHub Actions workflow as a keep-alive loop. It is not a supported or reliable way to obtain a permanent server.

## What this starter provides

- A Docker Compose definition for an Android emulator container with a browser-based VNC interface.
- A persistent local data mount for emulator state.
- A browser connection on port `6080`.
- ADB ports for optional developer access.

The emulator image requires a Linux host capable of running Android emulator containers. Hardware acceleration (KVM) is strongly recommended; without it, performance may be poor or the container may not start. Many managed development environments do not expose `/dev/kvm`.

## Start on a compatible Linux host

1. Install Docker Engine and the Docker Compose plugin.
2. Copy `.env.example` to `.env`, replace the sample VNC password with a strong unique password, and review the settings.
3. Start the service:

   ```bash
   docker compose up -d
   ```

4. Open `http://YOUR_SERVER_HOST:6080` in a browser.
5. Keep port 6080 private or protect it with a VPN/reverse-proxy authentication before exposing it to the internet.

To stop it: `docker compose down`. The `data/` directory is retained between container restarts.

## Installing apps

Use the emulator's Android interface to install apps you own or are authorized to use. For developer testing, ADB can install an APK with:

```bash
adb connect YOUR_SERVER_HOST:5555
adb install /path/to/your-app.apk
```

Do not expose ADB (port 5555) publicly. Restrict it to a trusted network.

## GitHub Free compatibility

This repository stores code and configuration only. It does not consume GitHub Actions minutes to keep a machine alive. A separate host may have its own free-tier limits, sleep policies, storage limits, and usage terms; check those before relying on overnight operation.

## Current status

This is an initial deployment scaffold, not a hosted emulator. No server has been provisioned and no 24/7 uptime is claimed.
