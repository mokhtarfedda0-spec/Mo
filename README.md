# ECLIPSE CITY: SHADOW & EVIDENCE

A 2D top-down, 3v3 supernatural detective MOBA / stealth-action game in a single HTML file. Vanilla JavaScript, HTML5 Canvas and Web Audio, with no frameworks, images, audio files or CDNs. The interface is in Arabic (RTL).

**مدينة الخسوف:** لعبة تحقيق وتخفٍّ، فريق التحقيق ضد فريق الظل.

## Play

Download `index.html` and open it in a desktop browser. It works offline.

## The match

The city is full of wandering civilians. Pick one of six roles; bots play the other five.

| Team | Goal | Roles |
|---|---|---|
| The Order (فريق التحقيق) | Capture all 3 Shadows within 3:30 | Seeker, Detective, Catcher |
| The Syndicate (فريق الظل) | Stay alive until time runs out; kill 30 civilians for a crushing victory | Killer, Thief, Hidden |

Order heroes respawn after 12 seconds. Captured Shadows stay out.

## Controls

| Action | Default | Arrow-key mode (menu option) |
|---|---|---|
| Move | WASD or arrows | Arrows |
| Abilities | Q, R (or right-click), E | Q, W, E |
| Aim | Mouse | Mouse |
| Attack / inspect clue | Left-click or Space | Left-click or Space |
| Pause | Esc or P | Esc or P |
| Mute | M | M |
| Spectate next teammate (after capture) | Tab | Tab |

## Code layout

Everything is in `index.html`, split into these sections: `CONFIG`, `AUDIO`, `MAP_GEN`, `ROLES`, `ENTITIES`, `PARTICLES_AND_FX`, `CLUE_SYSTEM`, `COMBAT_AND_ABILITIES`, `AI_DIRECTOR`, `RENDERER`, `UI_HUD` and `GAME_LOOP` (fixed 60 Hz timestep).

Match length, kill quota and difficulty values are in `CONFIG`; role stats are in `ROLES`.
