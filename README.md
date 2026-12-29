# Mini Square Football 3D — Prototype 0.1

A small browser-based 3D gameplay prototype for the agreed square-arena concept.

## Run
- Open `index.html` in a modern browser with internet access (Three.js is loaded from jsDelivr).
- For best results, serve this folder from a local web server or static hosting; some browsers restrict ES modules on `file://`.
- Mobile: use the on-screen joystick and SHOOT / SKILL / SPRINT buttons.
- Desktop: use WASD or arrow keys, Shift to sprint, Space is not assigned; click SHOOT.

## Included
- Angled 3D camera and square mini stadium.
- Four goals on four different sides.
- North/south standard goals; east/west handball-style smaller goals.
- Four player avatars and four automatic goalkeepers.
- Basic ball movement, shooting, simple AI movement, skill button and mobile controls.

## Not yet implemented
This is a visual/gameplay prototype, NOT the finished online multiplayer game.
- Online rooms, room codes, matchmaking and authoritative server.
- Queue/elimination and two-round points rules.
- Real goalkeeper save animation and robust physics.
- Account/profile, anti-cheat, ranking persistence and Android packaging.

Those need a multiplayer backend and a proper game engine build. This prototype is intended to validate the arena and basic feel first.
