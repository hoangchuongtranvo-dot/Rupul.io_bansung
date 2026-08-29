# RUBUL.IO FPS — GitHub Pages Edition

Original browser FPS project built with HTML, CSS, JavaScript ES Modules and Three.js. The visual design, primitive weapon/world models and gameplay logic are original to this project.

## Run locally
Use a static server because ES Modules should not be opened directly from `file://`.

```bash
python -m http.server 8080
```

Open `http://localhost:8080`.

## Deploy to GitHub Pages
1. Create a GitHub repository.
2. Upload the contents of this project to the repository root.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**.
5. Choose `main` and `/ (root)`.
6. Save and wait for GitHub Pages to publish.

All project paths are relative and the game requires no backend for offline mode.

## Controls
### PC
- WASD: move
- Mouse: look
- Left mouse: fire
- Right mouse: ADS
- Shift: sprint
- Space: jump
- C: crouch
- R: reload
- Esc: pause

### Mobile
- Left joystick: move
- Right side: look
- FIRE, ADS, R, JUMP buttons

## Admin demo account
- Username: `Admin`
- Password: `Kubo23032016@`
- Admin is always maximum level and receives a crown badge.

This is a frontend-only GitHub Pages demo. Client-side credentials cannot provide real production security. A real admin system must validate permissions on a backend.

## Important rules
- Registration rejects the reserved name `Admin` regardless of case.
- Registered usernames only allow letters and numbers, so `.` and `_` are rejected.
- Admin panel has separate GAME and USERS tabs.
- USERS supports +/− level and +/− currency for locally registered profiles.

## Graphics
LOW, MEDIUM, HIGH and ULTRA are available. The match includes a lightweight adaptive fallback that can reduce pixel ratio after sustained low FPS.

## Limitations
Online multiplayer, authoritative authentication, anti-cheat, cloud save and secure admin permissions require a backend and are intentionally not presented as available in this static build.
