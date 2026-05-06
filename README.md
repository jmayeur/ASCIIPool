# ASCII Pool

A browser-based 8-ball pool game where every ball is an ASCII character. No canvas sprites, no images — just `◎`, `O`, and `@` floating on green felt.

<img width="985" height="570" alt="image" src="https://github.com/user-attachments/assets/5ea62c9a-12d3-4ad9-a1c0-4102d971857e" />


## Play

Open `index.html` directly in a browser. No build step, no server required.

```
open index.html
```

## Controls

| Action | Input |
|---|---|
| Aim | Click anywhere and drag |
| Power | Drag distance |
| Shoot | Release mouse |
| Restart | `R` |

Touch / mobile is supported.

## Balls

| Char | Meaning |
|---|---|
| `◎` | Cue ball |
| `O` | Solid balls (1–8) — the red `O` is the 8-ball |
| `@` | Stripe balls (9–15) |

## Physics

Ball movement, collisions, and pocket detection use [Victor.js](https://victorjs.org) for 2D vector math. The library is vendored in `vendor/victor.js` as a plain browser global — no bundler needed.

- Elastic equal-mass ball-to-ball collisions
- Cushion restitution on all four rails
- Six pockets (corners + mid-rail)
- Friction decay until balls fully stop between shots
