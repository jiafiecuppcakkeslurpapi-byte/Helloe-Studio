[Uploading helloestudio.html…]()
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
  <meta name="theme-color" content="#141D24" />
  <title>HelloeStudio v1.1.0 · Crisp Uploads, Zero Limits</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #141D24;
      --panel: #1B2731;
      --panel-alt: #22313E;
      --text: #E6EFF4;
      --muted: #8FB3C2;
      --dim: #618B9E;
      --ice: #B6D0DC;
      --lavender: #B9A8DC;
      --iris: #7D6E9E;
      --slate: #3B5D70;
      --green: #B6D0DC;
      --orange: #B9A8DC;
      --red: #e08aa3;
      --r: 24px;
      --font: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", system-ui, sans-serif;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      margin: 0;
      color: var(--text);
      font-family: var(--font);
      -webkit-font-smoothing: antialiased;
    }

    body {
      min-height: 100vh;
      background: radial-gradient(120% 90% at 50% 0%, #22313E 0%, #141D24 64%, #0E151B 100%);
      overflow-x: hidden;
    }

    button {
      font: inherit;
      color: inherit;
      touch-action: manipulation;
    }

    button, .tab, .seg, .chip, .pill, .brand, .badge, .label, .eyebrow {
      -webkit-user-select: none;
      user-select: none;
    }

    /* ---------- Atmospheric Lavender & Slate Background ---------- */
    .aurora {
      position: fixed;
      inset: -20vmax;
      z-index: -2;
      pointer-events: none;
    }

    .aurora i {
      position: absolute;
      border-radius: 50%;
    }

    .aurora i:nth-child(1) {
      width: 110vmax;
      height: 70vmax;
      left: 50%;
      top: -38vmax;
      transform: translateX(-50%);
      background: radial-gradient(ellipse at center, rgba(185, 168, 220, 0.22), rgba(143, 179, 194, 0.08) 45%, transparent 70%);
    }

    .aurora i:nth-child(2) {
      width: 56vmax;
      height: 56vmax;
      right: -10vmax;
      bottom: -16vmax;
      background: radial-gradient(circle, rgba(125, 110, 158, 0.18), transparent 65%);
    }

    .bg-grid {
      position: fixed;
      inset: 0;
      z-index: -1;
      pointer-events: none;
      background-image:
        linear-gradient(rgba(182, 208, 220, 0.06) 1px, transparent 1px),
        linear-gradient(90deg, rgba(182, 208, 220, 0.06) 1px, transparent 1px);
      background-size: 64px 64px;
      -webkit-mask-image: radial-gradient(ellipse 75% 60% at 50% 0%, #000 0%, transparent 78%);
      mask-image: radial-gradient(ellipse 75% 60% at 50% 0%, #000 0%, transparent 78%);
    }

    /* ---------- Surface Cards & Glass ---------- */
    .glass {
      position: relative;
      background: linear-gradient(
        155deg,
        rgba(59, 93, 112, 0.42),
        rgba(34, 49, 62, 0.72) 45%,
        rgba(27, 39, 49, 0.88) 82%,
        rgba(125, 110, 158, 0.24)
      );
      border-radius: var(--r);
      box-shadow:
        inset 0 1px 0 rgba(182, 208, 220, 0.32),
        inset 0 -1px 0 rgba(185, 168, 220, 0.12),
        0 28px 68px -24px rgba(10, 15, 20, 0.85);
    }

    .glass::before {
      content: "";
      position: absolute;
      inset: 0;
      border-radius: inherit;
      padding: 1.2px;
      pointer-events: none;
      background: linear-gradient(
        150deg,
        rgba(185, 168, 220, 0.55),
        rgba(143, 179, 194, 0.16) 35%,
        rgba(59, 93, 112, 0.08) 65%,
        rgba(182, 208, 220, 0.35)
      );
      -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
      -webkit-mask-composite: xor;
      mask-composite: exclude;
    }

    /* ---------- Floating Navigation ---------- */
    .nav {
      position: sticky;
      top: calc(14px + env(safe-area-inset-top));
      z-index: 20;
      display: flex;
      justify-content: center;
      padding: 0 20px;
    }

    .nav-in {
      --r: 999px;
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 6px 10px 6px 16px;
      max-width: 1380px;
      width: 100%;
      background: rgba(27, 39, 49, 0.88);
      backdrop-filter: blur(18px) saturate(150%);
      -webkit-backdrop-filter: blur(18px) saturate(150%);
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 800;
      letter-spacing: .16em;
      font-size: 13px;
      text-decoration: none;
      color: var(--text);
      white-space: nowrap;
    }

    .brand b {
      font-weight: 600;
      color: var(--lavender);
      letter-spacing: .04em;
    }

    .tabs {
      display: flex;
      gap: 4px;
      margin: 0 auto;
    }

    .tab {
      background: none;
      border: 0;
      padding: 9px 16px;
      border-radius: 999px;
      cursor: pointer;
      color: var(--muted);
      text-decoration: none;
      font-size: 13.5px;
      font-weight: 500;
      white-space: nowrap;
      transition: color .2s, background .25s, box-shadow .25s;
    }

    .tab:hover {
      color: var(--text);
    }

    .tab.on {
      color: var(--text);
      background: rgba(185, 168, 220, 0.24);
      box-shadow: inset 0 1px 0 rgba(185, 168, 220, 0.4);
    }

    .badge {
      display: flex;
      align-items: center;
      gap: 7px;
      border: 0;
      cursor: pointer;
      font-size: 13px;
      font-weight: 700;
      padding: 8px 15px;
      border-radius: 999px;
      color: #141D24;
      background: linear-gradient(180deg, #CEC0EA 0%, #B9A8DC 60%, #9E8BC9 100%);
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.65), 0 6px 18px rgba(185, 168, 220, 0.35);
      white-space: nowrap;
      transition: transform .15s, box-shadow .25s;
    }

    .badge:hover {
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.8), 0 8px 24px rgba(185, 168, 220, 0.5);
    }

    .badge:active {
      transform: scale(.95);
    }

    .badge .inf {
      font-size: 15px;
      line-height: 1;
    }

    /* ---------- Widescreen Landscape Layout ---------- */
    main {
      max-width: 1380px;
      margin: 0 auto;
      padding: 32px 28px calc(84px + env(safe-area-inset-bottom));
    }

    .view {
      display: none;
    }

    .view.on {
      display: block;
      animation: rise .45s cubic-bezier(.2, .8, .2, 1);
    }

    @keyframes rise {
      from { opacity: 0; transform: translateY(12px); }
      to { opacity: 1; transform: none; }
    }

    .hero {
      display: grid;
      grid-template-columns: minmax(0, 1.52fr) minmax(320px, 0.82fr);
      gap: 22px;
      align-items: stretch;
      margin-bottom: 22px;
    }

    .hero-top {
      grid-column: 1 / -1;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 24px;
      padding: 20px 26px;
      border-radius: var(--r);
      background: linear-gradient(135deg, rgba(59, 93, 112, 0.36), rgba(27, 39, 49, 0.78) 65%, rgba(125, 110, 158, 0.22));
      border: 1px solid rgba(143, 179, 194, 0.24);
      box-shadow: inset 0 1px 0 rgba(182, 208, 220, 0.25), 0 24px 60px -28px rgba(10, 15, 20, 0.85);
    }

    .hero-copy {
      max-width: 760px;
      min-width: 0;
    }

    .eyebrow {
      margin: 0 0 10px;
      padding: 6px 13px;
      border-radius: 999px;
      background: rgba(125, 110, 158, 0.25);
      color: var(--ice);
      box-shadow: inset 0 1px 0 rgba(185, 168, 220, 0.34);
      font-size: 11px;
      font-weight: 700;
      letter-spacing: .18em;
      display: inline-flex;
      align-items: center;
      gap: 8px;
    }

    .eyebrow::before {
      content: "";
      width: 6px;
      height: 6px;
      border-radius: 50%;
      background: var(--lavender);
      box-shadow: 0 0 10px var(--lavender);
    }

    h1 {
      margin: 0;
      font-size: clamp(32px, 4.1vw, 52px);
      line-height: 1.08;
      padding: .02em 0 .14em;
      font-weight: 800;
      letter-spacing: -.03em;
      background: linear-gradient(180deg, #E6EFF4 25%, #B6D0DC 70%, #B9A8DC 100%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }

    .tq {
      margin-left: -.04em;
    }

    .lead {
      margin: 8px 0 0;
      color: var(--muted);
      font-size: 15px;
      max-width: 680px;
      line-height: 1.52;
    }

    .trust {
      display: flex;
      flex-wrap: wrap;
      justify-content: flex-end;
      gap: 8px;
      flex-shrink: 0;
    }

    .trust span {
      font-size: 12.5px;
      color: var(--muted);
      padding: 7px 13px;
      border-radius: 999px;
      background: rgba(59, 93, 112, 0.34);
      box-shadow: inset 0 1px 0 rgba(182, 208, 220, 0.22);
      white-space: nowrap;
    }

    .trust b {
      color: var(--text);
      font-weight: 700;
      margin-right: 4px;
    }

    /* ---------- Main Landscape Stage Card ---------- */
    .hero .main-card {
      width: 100%;
      min-height: 350px;
      text-align: left;
      padding: 0;
      display: flex;
      flex-direction: column;
    }

    .card-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 14px 18px;
      border-bottom: 1px solid rgba(143, 179, 194, 0.15);
      position: relative;
      z-index: 1;
    }

    .seg {
      display: inline-flex;
      background: rgba(20, 29, 36, 0.65);
      border-radius: 999px;
      padding: 4px;
      gap: 2px;
      box-shadow: inset 0 1px 2px rgba(0, 0, 0, .4), inset 0 -1px 0 rgba(182, 208, 220, .08);
    }

    .seg span {
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 12.5px;
      color: var(--dim);
      font-weight: 500;
      transition: .3s cubic-bezier(.2, .8, .2, 1);
    }

    .seg span.on {
      background: rgba(185, 168, 220, 0.25);
      color: var(--text);
      box-shadow: inset 0 1px 0 rgba(185, 168, 220, 0.4), 0 2px 8px rgba(0, 0, 0, .3);
    }

    .seg span.past {
      color: var(--muted);
    }

    .drop {
      position: relative;
      z-index: 1;
      margin: 16px;
      flex: 1;
      border-radius: 20px;
      display: flex;
      flex-direction: row;
      align-items: center;
      justify-content: space-between;
      gap: 24px;
      text-align: left;
      padding: 28px 30px;
      transition: background .3s, transform .3s, border-color .3s;
      background: radial-gradient(120% 90% at 50% 0%, rgba(185, 168, 220, 0.11), transparent 70%);
      border: 1.5px dashed rgba(143, 179, 194, 0.35);
    }

    .drop.over {
      background: radial-gradient(120% 90% at 50% 0%, rgba(185, 168, 220, 0.22), transparent 75%);
      border-color: var(--lavender);
      transform: scale(.996);
    }

    .drop-meta {
      flex: 1;
      min-width: 0;
    }

    .drop h2 {
      margin: 0 0 6px;
      font-size: 21px;
      font-weight: 700;
      letter-spacing: -.01em;
    }

    .drop p {
      margin: 0;
      font-size: 14px;
    }

    .drop-ic {
      --r: 18px;
      width: 60px;
      height: 60px;
      flex-shrink: 0;
      display: grid;
      place-items: center;
      color: var(--text);
      animation: breathe 3.4s ease-in-out infinite;
    }

    @keyframes breathe {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-3px); }
    }

    .drop.over .drop-ic {
      animation: none;
      transform: scale(1.06);
    }

    .has-items .drop {
      display: none;
    }

    /* ---------- Right Side Landscape Telemetry Deck ---------- */
    .hero-side {
      display: flex;
      flex-direction: column;
      min-width: 0;
    }

    .hero-side .card {
      padding: 22px 24px;
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .hero-side .card > * {
      position: relative;
      z-index: 1;
    }

    .spec-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 10px;
      margin: 14px 0 18px;
    }

    .spec-tile {
      padding: 11px 13px;
      border-radius: 14px;
      background: var(--panel-alt);
      border: 1px solid rgba(143, 179, 194, 0.16);
    }

    .spec-tile small {
      display: block;
      font-size: 11px;
      color: var(--muted);
      margin-bottom: 3px;
    }

    .spec-tile strong {
      font-size: 13.5px;
      color: var(--text);
      font-weight: 700;
    }

    /* ---------- Queue List ---------- */
    .queue {
      list-style: none;
      margin: 0;
      padding: 10px;
      flex: 1;
      overflow-y: auto;
      position: relative;
      z-index: 1;
    }

    .item {
      display: grid;
      grid-template-columns: 48px 1fr auto;
      gap: 14px;
      align-items: center;
      padding: 14px;
      border-radius: 18px;
      transition: background .25s;
      animation: rowIn .4s cubic-bezier(.2, .8, .2, 1) both;
    }

    @keyframes rowIn {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: none; }
    }

    .item:hover {
      background: rgba(182, 208, 220, 0.06);
    }

    .thumb {
      width: 48px;
      height: 48px;
      border-radius: 14px;
      display: grid;
      place-items: center;
      color: var(--muted);
      background: linear-gradient(160deg, rgba(143, 179, 194, 0.2), rgba(59, 93, 112, 0.12));
      box-shadow: inset 0 1px 0 rgba(182, 208, 220, 0.22);
    }

    .thumb.ok {
      color: var(--ice);
      background: linear-gradient(160deg, rgba(182, 208, 220, 0.3), rgba(97, 139, 158, 0.12));
    }

    .thumb.bad {
      color: var(--red);
      background: linear-gradient(160deg, rgba(224, 138, 163, 0.28), rgba(125, 110, 158, 0.1));
    }

    .iname {
      font-weight: 600;
      font-size: 15px;
      overflow-wrap: anywhere;
    }

    .chips {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-top: 7px;
    }

    .chip {
      font-size: 12px;
      color: var(--muted);
      background: rgba(59, 93, 112, 0.35);
      padding: 3px 10px;
      border-radius: 999px;
      box-shadow: inset 0 1px 0 rgba(182, 208, 220, 0.12);
    }

    .err {
      color: var(--red);
      font-size: 13px;
      margin-top: 7px;
    }

    .bar {
      height: 5px;
      background: rgba(59, 93, 112, 0.35);
      border-radius: 9px;
      margin-top: 11px;
      overflow: hidden;
    }

    .bar i {
      display: block;
      height: 100%;
      width: 0;
      border-radius: 9px;
      transition: width .25s;
      background: linear-gradient(90deg, #618B9E, #B6D0DC, #B9A8DC);
      box-shadow: 0 0 12px rgba(185, 168, 220, 0.5);
    }

    .iact {
      display: flex;
      gap: 8px;
      align-items: center;
    }

    .pill {
      font-size: 12px;
      font-weight: 600;
      padding: 6px 12px;
      border-radius: 999px;
      white-space: nowrap;
    }

    .pill.ready { background: rgba(97, 139, 158, 0.24); color: var(--muted); }
    .pill.working { background: rgba(185, 168, 220, 0.24); color: var(--lavender); }
    .pill.done { background: rgba(182, 208, 220, 0.22); color: var(--ice); }
    .pill.bad, .pill.error { background: rgba(224, 138, 163, 0.2); color: var(--red); }

    .icon-btn {
      width: 34px;
      height: 34px;
      border-radius: 12px;
      border: 0;
      background: transparent;
      cursor: pointer;
      color: var(--muted);
      display: grid;
      place-items: center;
      transition: .2s;
    }

    .icon-btn:hover {
      background: rgba(182, 208, 220, 0.14);
      color: var(--text);
    }

    .icon-btn:active {
      transform: scale(.94);
    }

    .card-foot {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 16px 18px;
      border-top: 1px solid rgba(143, 179, 194, 0.15);
      position: relative;
      z-index: 1;
    }

    .card-foot[hidden] {
      display: none;
    }

    .sp {
      flex: 1;
    }

    /* ---------- Buttons ---------- */
    .btn {
      position: relative;
      z-index: 1;
      border: 0;
      cursor: pointer;
      border-radius: 999px;
      padding: 12px 22px;
      font-size: 14px;
      font-weight: 600;
      white-space: nowrap;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      transition: transform .18s cubic-bezier(.2, .8, .2, 1), box-shadow .25s, opacity .2s, background .25s;
    }

    .btn:active {
      transform: scale(.96);
    }

    .btn.sm {
      padding: 8px 14px;
      font-size: 13px;
    }

    .btn.light {
      color: #141D24;
      background: linear-gradient(180deg, #CEC0EA 0%, #B9A8DC 55%, #9E8BC9 100%);
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.65), 0 8px 24px -6px rgba(185, 168, 220, 0.45);
      overflow: hidden;
    }

    .btn.light:hover {
      background: linear-gradient(180deg, #DDD2F2 0%, #C5B6E4 100%);
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.8), 0 12px 32px -6px rgba(185, 168, 220, 0.62);
    }

    .btn.light:disabled {
      opacity: .38;
      cursor: default;
      box-shadow: none;
    }

    .btn.ghost {
      color: var(--text);
      background: rgba(97, 139, 158, 0.24);
      box-shadow: inset 0 1px 0 rgba(182, 208, 220, 0.22);
    }

    .btn.ghost:hover {
      background: rgba(125, 110, 158, 0.36);
    }

    .btn.wide {
      width: 100%;
      margin-top: auto;
    }

    /* ---------- Bottom 3 Horizontal Cards ---------- */
    .cards3 {
      max-width: 1380px;
      margin: 0 auto;
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 22px;
      align-items: stretch;
    }

    .cards3 > .card {
      padding: 22px 24px;
      display: flex;
      flex-direction: column;
      transition: transform .35s cubic-bezier(.2, .8, .2, 1), box-shadow .35s ease;
    }

    .cards3 > .card:hover {
      transform: translateY(-4px);
    }

    .cards3 > .card > * {
      position: relative;
      z-index: 1;
    }

    .muted {
      color: var(--muted);
    }

    .small {
      font-size: 13px;
    }

    .label {
      margin: 0 0 14px;
      color: var(--dim);
      font-size: 11px;
      font-weight: 700;
      letter-spacing: .2em;
    }

    .big {
      font-size: 52px;
      font-weight: 800;
      letter-spacing: -.04em;
      line-height: 1;
      display: flex;
      align-items: baseline;
      gap: 10px;
    }

    .big span {
      padding-bottom: .12em;
      background: linear-gradient(180deg, #E6EFF4 25%, #B6D0DC 70%, #B9A8DC 100%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }

    .big small {
      font-size: 15px;
      font-weight: 500;
      letter-spacing: 0;
      color: var(--muted);
    }

    .meter {
      height: 6px;
      background: rgba(59, 93, 112, 0.35);
      border-radius: 9px;
      margin: 14px 0 12px;
      overflow: hidden;
    }

    .meter i {
      display: block;
      height: 100%;
      width: 100%;
      border-radius: 9px;
      background: linear-gradient(90deg, #618B9E, #B6D0DC, #B9A8DC);
      box-shadow: 0 0 14px rgba(185, 168, 220, 0.45);
    }

    .row-kv {
      display: flex;
      justify-content: space-between;
      font-size: 14px;
      padding: 8px 0;
      border-top: 1px solid rgba(143, 179, 194, 0.14);
    }

    .row-kv span {
      color: var(--muted);
    }

    .row-kv:last-of-type {
      margin-bottom: 16px;
    }

    .why {
      list-style: none;
      margin: 0;
      padding: 0;
      display: grid;
      gap: 14px;
    }

    .why li {
      display: grid;
      grid-template-columns: 38px 1fr;
      gap: 12px;
      align-items: start;
    }

    .why-ic {
      width: 38px;
      height: 38px;
      border-radius: 12px;
      display: grid;
      place-items: center;
      font-size: 12px;
      font-weight: 800;
      color: var(--text);
      background: rgba(125, 110, 158, 0.32);
      box-shadow: inset 0 1px 0 rgba(185, 168, 220, 0.35);
    }

    .why b {
      display: block;
      font-size: 14.5px;
      font-weight: 600;
      margin-bottom: 2px;
    }

    .why div span {
      font-size: 13.5px;
      color: var(--muted);
      line-height: 1.45;
    }

    .checks {
      margin: 0 0 18px;
      padding: 0;
      list-style: none;
      counter-reset: c;
      display: grid;
      gap: 14px;
      font-size: 14px;
      line-height: 1.5;
      color: var(--muted);
    }

    .checks li {
      counter-increment: c;
      display: grid;
      grid-template-columns: 26px 1fr;
      gap: 10px;
    }

    .checks li::before {
      content: counter(c);
      width: 24px;
      height: 24px;
      border-radius: 50%;
      display: grid;
      place-items: center;
      font-size: 12px;
      font-weight: 700;
      color: var(--text);
      background: rgba(125, 110, 158, 0.32);
      box-shadow: inset 0 1px 0 rgba(185, 168, 220, 0.35);
    }

    .checks b {
      color: var(--text);
      font-weight: 600;
    }

    code {
      background: rgba(59, 93, 112, 0.38);
      padding: 2px 6px;
      border-radius: 6px;
      color: var(--ice);
    }

    /* ---------- Checker & How It Works Views (Landscape) ---------- */
    .view-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 24px;
      padding: 20px 26px;
      border-radius: var(--r);
      background: linear-gradient(135deg, rgba(59, 93, 112, 0.36), rgba(27, 39, 49, 0.78) 65%, rgba(125, 110, 158, 0.22));
      border: 1px solid rgba(143, 179, 194, 0.24);
      box-shadow: inset 0 1px 0 rgba(182, 208, 220, 0.25), 0 24px 60px -28px rgba(10, 15, 20, 0.85);
      text-align: left;
    }

    .view-head h1 {
      font-size: clamp(30px, 3.6vw, 46px);
      padding-bottom: .08em;
      margin-bottom: 0;
    }

    .view-head .lead {
      margin: 6px 0 0;
      font-size: 15px;
      max-width: 620px;
    }

    .checker {
      max-width: 1380px;
      margin: 22px auto 0;
      display: grid;
      grid-template-columns: 1.15fr 0.85fr;
      gap: 0;
      text-align: left;
      padding: 0;
    }

    .checker > * {
      position: relative;
      z-index: 1;
    }

    .checker .small-drop {
      margin: 18px;
      padding: 36px 28px;
      min-height: 270px;
      flex-direction: row;
      align-items: center;
      justify-content: space-between;
    }

    .checker .small-drop h2 {
      margin: 0 0 6px;
      font-size: 21px;
    }

    .checker .small-drop p {
      margin: 0;
      font-size: 14px;
    }

    .chk-side {
      padding: 24px 28px 24px 12px;
      display: flex;
      flex-direction: column;
      justify-content: center;
    }

    .result {
      margin-top: 16px;
      padding: 18px 20px;
      border-radius: 18px;
      background: rgba(34, 49, 62, 0.72);
      box-shadow: inset 0 1px 0 rgba(182, 208, 220, 0.16);
    }

    .result h2 {
      margin: 0 0 6px;
      font-size: 19px;
    }

    .result.ok h2 { color: var(--ice); }
    .result.no h2 { color: var(--lavender); }

    .how {
      max-width: 1380px;
      margin: 22px auto 0;
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 18px;
      text-align: left;
    }

    .how .card {
      padding: 22px;
      display: flex;
      flex-direction: column;
    }

    .how .card > * {
      position: relative;
      z-index: 1;
    }

    .how .n {
      font-weight: 800;
      font-size: 12px;
      letter-spacing: .16em;
      color: var(--lavender);
    }

    .how h2 {
      margin: 10px 0 8px;
      font-size: 19px;
      letter-spacing: -.01em;
    }

    .how p {
      margin: 0;
      line-height: 1.55;
      font-size: 14px;
    }

    /* ---------- Info Modal & Toast ---------- */
    .sheet-bg {
      position: fixed;
      inset: 0;
      z-index: 60;
      background: rgba(10, 15, 20, 0.78);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
      animation: fadeBg .22s ease;
    }

    .sheet-bg[hidden] {
      display: none;
    }

    .sheet {
      width: 100%;
      max-width: 440px;
      padding: 28px 24px 22px;
      text-align: center;
      background: linear-gradient(155deg, #22313E, #1B2731 55%, #141D24) !important;
      animation: sheetUp .3s cubic-bezier(.2, .8, .2, 1);
    }

    .sheet > * {
      position: relative;
      z-index: 1;
    }

    .unl-mark {
      width: 64px;
      height: 64px;
      margin: 0 auto;
      border-radius: 20px;
      display: grid;
      place-items: center;
      color: #141D24;
      background: linear-gradient(180deg, #CEC0EA 0%, #B9A8DC 100%);
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.7), 0 12px 30px rgba(185, 168, 220, 0.28);
    }

    .sheet h2 {
      margin: 14px 0 6px;
      font-size: 22px;
    }

    .sheet p {
      margin: 0 0 18px;
      font-size: 15px;
      line-height: 1.45;
    }

    .sheet-steps {
      list-style: none;
      margin: 0 0 16px;
      padding: 0;
      display: grid;
      gap: 10px;
      text-align: left;
    }

    .sheet-steps li {
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 12px 14px;
      border-radius: 16px;
      background: rgba(59, 93, 112, 0.28);
      box-shadow: inset 0 1px 0 rgba(182, 208, 220, 0.14);
      font-size: 14px;
      color: var(--muted);
    }

    .sheet-steps b {
      color: var(--text);
      font-weight: 600;
      margin-right: 4px;
    }

    .sheet-steps .ico {
      width: 34px;
      height: 34px;
      border-radius: 10px;
      display: grid;
      place-items: center;
      flex: none;
      font-size: 13px;
      font-weight: 800;
      color: var(--text);
      background: rgba(125, 110, 158, 0.35);
      box-shadow: inset 0 1px 0 rgba(185, 168, 220, 0.3);
    }

    @keyframes sheetUp {
      from { transform: translateY(24px); opacity: 0; }
      to { transform: none; opacity: 1; }
    }

    @keyframes fadeBg {
      from { opacity: 0; }
      to { opacity: 1; }
    }

    .toast {
      position: fixed;
      bottom: 24px;
      left: 50%;
      transform: translateX(-50%) translateY(20px);
      --r: 18px;
      padding: 13px 20px;
      font-size: 14px;
      opacity: 0;
      pointer-events: none;
      transition: .3s cubic-bezier(.2, .8, .2, 1);
      z-index: 50;
    }

    .toast.on {
      opacity: 1;
      transform: translateX(-50%);
    }

    /* ---------- Responsive Breakpoints ---------- */
    @media (max-width: 1120px) {
      .hero { grid-template-columns: 1fr; }
      .how { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .checker { grid-template-columns: 1fr; }
      .chk-side { padding: 8px 24px 24px; }
    }

    @media (max-width: 1020px) {
      .cards3 { grid-template-columns: 1fr; }
    }

    @media (max-width: 880px) {
      main { padding: 24px 16px 84px; }
      .nav-in { flex-wrap: wrap; padding: 8px; gap: 6px; --r: 24px; }
      .tabs { order: 3; width: 100%; margin: 0; justify-content: space-between; }
      .tab { flex: 1; padding: 8px 6px; font-size: 13px; }
      .hero-top, .view-head { flex-direction: column; align-items: flex-start; padding: 18px 20px; }
      .trust { justify-content: flex-start; }
      .drop, .checker .small-drop { flex-direction: column; text-align: center; padding: 34px 20px; }
      .cards3 { grid-template-columns: 1fr; }
      .cards3 > .card:last-child { grid-column: auto; }
      .how { grid-template-columns: 1fr; }
      .item { grid-template-columns: 44px 1fr; }
      .iact { grid-column: 1 / -1; justify-content: flex-end; }
    }
  </style>
</head>
<body>
  <!-- Atmospheric Background -->
  <div class="aurora" aria-hidden="true"><i></i><i></i></div>
  <div class="bg-grid" aria-hidden="true"></div>

  <!-- Floating Navigation -->
  <header class="nav">
    <nav class="nav-in glass" aria-label="Primary">
      <a class="brand" href="#opt" data-view="opt">
        <span class="bow-logo" aria-hidden="true">
          <svg viewBox="0 0 36 36" width="30" height="30" fill="none">
            <rect width="36" height="36" rx="10" fill="url(#bowGradBg)" />
            <defs>
              <linearGradient id="bowGradBg" x1="0" y1="0" x2="36" y2="36" gradientUnits="userSpaceOnUse">
                <stop offset="0%" stop-color="#3B5D70" />
                <stop offset="100%" stop-color="#1B2731" />
              </linearGradient>
              <linearGradient id="bowRibbon" x1="6" y1="8" x2="30" y2="28" gradientUnits="userSpaceOnUse">
                <stop offset="0%" stop-color="#B9A8DC" />
                <stop offset="55%" stop-color="#B6D0DC" />
                <stop offset="100%" stop-color="#7D6E9E" />
              </linearGradient>
            </defs>
            <path d="M18 17.5C14.2 12.2 7.5 10.5 6.8 15.2C6.1 19.8 13.5 19.6 18 17.5Z" fill="url(#bowRibbon)" />
            <path d="M18 17.5C21.8 12.2 28.5 10.5 29.2 15.2C29.9 19.8 22.5 19.6 18 17.5Z" fill="url(#bowRibbon)" />
            <path d="M16.5 19L11.5 27.5L14.5 26.2L16.2 28.5L18 20" fill="#8FB3C2" />
            <path d="M19.5 19L24.5 27.5L21.5 26.2L19.8 28.5L18 20" fill="#B9A8DC" />
            <rect x="15.6" y="15.2" width="4.8" height="4.8" rx="2.2" fill="#E6EFF4" />
          </svg>
        </span>
        <span>HELLOESTUDIO</span>
        <b>v1.1.0</b>
      </a>

      <div class="tabs" role="tablist">
        <a class="tab on" href="#opt" data-view="opt">Optimizer</a>
        <a class="tab" href="#chk" data-view="chk">Checker</a>
        <a class="tab" href="#how" data-view="how">How it works</a>
      </div>

      <button class="badge" id="unl" type="button" title="Free and unlimited">
        <span class="inf">∞</span>
        <span>v1.1.0</span>
      </button>
    </nav>
  </header>

  <main>
    <!-- ==================== VIEW 1: OPTIMIZER ==================== -->
    <section class="view on" id="v-opt">
      <div class="hero">
        <div class="hero-top">
          <div class="hero-copy">
            <div class="eyebrow">HELLOESTUDIO · WIDESCREEN v1.1.0</div>
            <h1>Keep every frame <span class="tq">razor sharp.</span></h1>
            <p class="lead">Ship your edits straight from your browser without cloud queues or bitrate loss. Everything happens locally on your device—zero uploads, zero paywalls, zero caps.</p>
          </div>

          <div class="trust">
            <span><b>Local-First</b> Processing</span>
            <span><b>No</b> Re-encoding</span>
            <span><b>v1.1.0</b> Bow Edition</span>
          </div>
        </div>

        <!-- Left Widescreen Stage Card -->
        <div class="main-card glass" id="main-card">
          <div class="card-head">
            <div class="seg" id="steps" aria-label="Progress">
              <span data-s="1" class="on">1. Load clips</span>
              <span data-s="2">2. Align</span>
              <span data-s="3">3. Export HD</span>
            </div>
            <span class="muted small" id="count"></span>
          </div>

          <div class="drop" id="drop">
            <div class="drop-ic glass">
              <svg viewBox="0 0 24 24" width="28" height="28" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
                <path d="M12 16V4M7 9l5-5 5 5" />
                <path d="M4 15v3a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-3" />
              </svg>
            </div>
            <div class="drop-meta">
              <h2>Bring in your MP4 or MOV cuts</h2>
              <p class="muted">Any aspect ratio or frame rate · stitched locally in a widescreen flash</p>
            </div>
            <input type="file" id="file-picker" accept="video/mp4,video/quicktime,.mp4,.mov,.m4v" multiple hidden />
            <button class="btn light" id="pick" type="button">Browse clips</button>
          </div>

          <ul class="queue" id="queue"></ul>

          <div class="card-foot" id="foot" hidden>
            <button class="btn ghost sm" id="add-more" type="button">+ Add clips</button>
            <span class="sp"></span>
            <button class="btn ghost sm" id="tiktok" type="button">TikTok Studio ↗</button>
            <button class="btn light" id="go" type="button">Prepare HD</button>
          </div>
        </div>

        <!-- Right Side Telemetry & Spec Deck -->
        <aside class="hero-side">
          <div class="card glass">
            <div>
              <p class="label">WORKSPACE TELEMETRY</p>
              <div class="big"><span id="done-n" data-v="0">0</span><small id="done-lbl">clips prepped</small></div>
              <div class="meter"><i></i></div>
              <div class="spec-grid">
                <div class="spec-tile">
                  <small>Build</small>
                  <strong>HelloeStudio v1.1.0</strong>
                </div>
                <div class="spec-tile">
                  <small>Pixel Fidelity</small>
                  <strong>Untouched stream</strong>
                </div>
                <div class="spec-tile">
                  <small>Cloud Transfer</small>
                  <strong>None—local only</strong>
                </div>
                <div class="spec-tile">
                  <small>Output Format</small>
                  <strong>_HD.mp4</strong>
                </div>
              </div>
            </div>
            <button class="btn ghost wide" id="share-site" type="button">Share HelloeStudio</button>
          </div>
        </aside>
      </div>

      <!-- Three Bottom Horizontal Cards -->
      <div class="cards3">
        <div class="card glass">
          <p class="label">SESSION SUMMARY</p>
          <div class="row-kv" style="border-top:0;padding-top:0;"><span>Version</span><b>HelloeStudio v1.1.0</b></div>
          <div class="row-kv"><span>Compression</span><b>0% re-encode</b></div>
          <div class="row-kv"><span>Privacy</span><b>Stays on your device</b></div>
          <div class="row-kv"><span>Usage cap</span><b>Unlimited</b></div>
          <button class="btn ghost wide" id="open-info-card" type="button">View v1.1.0 details</button>
        </div>

        <div class="card glass">
          <p class="label">CRAFT &amp; SPEED</p>
          <ul class="why">
            <li>
              <div class="why-ic">01</div>
              <div><b>Smart atom tuning</b><span>Refines MP4/MOV container headers while leaving your actual video frames alone.</span></div>
            </li>
            <li>
              <div class="why-ic">02</div>
              <div><b>Built for big timelines</b><span>Scans only the header map so heavy exports finish almost instantaneously.</span></div>
            </li>
            <li>
              <div class="why-ic">03</div>
              <div><b>Private workspace</b><span>Your drafts never leave your screen or get staged on external servers.</span></div>
            </li>
          </ul>
        </div>
      </div>
    </section>

    <!-- ==================== VIEW 2: CHECKER ==================== -->
    <section class="view" id="v-chk">
      <div class="view-head">
        <div>
          <div class="eyebrow">HEADER SCANNER · v1.1.0</div>
          <h1>Verify any clip <span class="tq">first.</span></h1>
          <p class="lead">Scan local MP4 or MOV metadata side-by-side to check audio codec compatibility, sample rate, and patch status in seconds.</p>
        </div>
        <div class="trust">
          <span><b>Zero</b> Upload</span>
          <span><b>Instant</b> Atom Read</span>
        </div>
      </div>

      <div class="checker glass">
        <div class="drop small-drop" id="chk-drop">
          <div class="drop-ic glass">
            <svg viewBox="0 0 24 24" width="26" height="26" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
              <circle cx="11" cy="11" r="7" /><path d="m20 20-3.5-3.5" />
            </svg>
          </div>
          <div class="drop-meta">
            <h2>Drop a clip to scan</h2>
            <p class="muted">Reads container atoms only · zero upload</p>
          </div>
          <input type="file" id="chk-file" accept="video/mp4,video/quicktime,.mp4,.mov,.m4v" hidden />
          <button class="btn light" id="chk-pick" type="button">Pick clip</button>
        </div>

        <div class="chk-side">
          <p class="label">SCAN DIAGNOSTICS</p>
          <ul class="why">
            <li>
              <div class="why-ic">MP4</div>
              <div><b>Container structure</b><span>Flags fragmented files so you can export a clean standard MP4 first.</span></div>
            </li>
            <li>
              <div class="why-ic">AAC</div>
              <div><b>Sound track check</b><span>Verifies <code>mp4a</code> AAC audio and checks sample rate support.</span></div>
            </li>
          </ul>
          <div id="chk-out"></div>
        </div>
      </div>
    </section>

    <!-- ==================== VIEW 3: HOW IT WORKS ==================== -->
    <section class="view" id="v-how">
      <div class="view-head">
        <div>
          <div class="eyebrow">UNDER THE HOOD · HELLOE STUDIO v1.1.0</div>
          <h1>No re-renders. <span class="tq">Full detail.</span></h1>
          <p class="lead">Four-stage horizontal pipeline showing how HelloeStudio preps exports without compressing away crisp motion or color.</p>
        </div>
        <div class="trust">
          <span><b>4-Stage</b> Pipeline</span>
          <span><b>Bit-Exact</b> Frames</span>
        </div>
      </div>

      <div class="how">
        <div class="card glass">
          <span class="n">STEP 01</span>
          <h2>Targeted Header Read</h2>
          <p class="muted">Uses <code>File.slice()</code> to inspect the <code>moov</code> atom directly, avoiding full-file memory loads even on large exports.</p>
        </div>
        <div class="card glass">
          <span class="n">STEP 02</span>
          <h2>Sliced Blob Assembly</h2>
          <p class="muted">Keeps your original frame data intact and assembles a clean <code>_HD.mp4</code> Blob straight from existing file slices.</p>
        </div>
        <div class="card glass">
          <span class="n">STEP 03</span>
          <h2>AAC Tail Framing</h2>
          <p class="muted">Adds properly formatted AAC configuration frames at the end so uploads hand off smoothly.</p>
        </div>
        <div class="card glass">
          <span class="n">STEP 04</span>
          <h2>Works Anywhere Offline</h2>
          <p class="muted">Runs completely inside your browser tab—ideal for quick checks and exports even with spotty signal.</p>
        </div>
      </div>
    </section>
  </main>

  <!-- Version & Unlimited Explainer Modal -->
  <div class="sheet-bg" id="unl-sheet" hidden>
    <div class="sheet glass" role="dialog" aria-modal="true" aria-label="About HelloeStudio v1.1.0">
      <div class="unl-mark">
        <svg viewBox="0 0 24 24" width="32" height="32" fill="none" aria-hidden="true">
          <path d="M12 11.5C9.2 7.5 4.2 6.2 3.6 9.8C3 13.4 8.6 13.2 12 11.5Z" fill="currentColor" />
          <path d="M12 11.5C14.8 7.5 19.8 6.2 20.4 9.8C21 13.4 15.4 13.2 12 11.5Z" fill="currentColor" />
          <path d="M10.8 12.8L7 19.2L9.3 18.2L10.6 20L12 13.5" fill="currentColor" opacity="0.85" />
          <path d="M13.2 12.8L17 19.2L14.7 18.2L13.4 20L12 13.5" fill="currentColor" opacity="0.85" />
          <circle cx="12" cy="11.6" r="2.1" fill="currentColor" />
        </svg>
      </div>
      <h2>HelloeStudio v1.1.0</h2>
      <p class="muted">Open, unlimited browser-side prep for your video edits.</p>
      <ul class="sheet-steps">
        <li><span class="ico">0$</span><span><b>Always free</b> with no hidden tiers, credits, or locked tools.</span></li>
        <li><span class="ico">∞</span><span><b>As many clips as you want</b>—processed locally on your own hardware.</span></li>
      </ul>
      <button class="btn light wide" id="unl-close" type="button">Sounds good</button>
    </div>
  </div>

  <!-- Toast Notification -->
  <div class="toast glass" id="toast" role="status" aria-live="polite"></div>

  <script>
    /* =========================================================================
       1. CLIENT-SIDE MP4/MOV CONTAINER ENGINE (Zero-Copy Blob Patcher & Inspector)
       ========================================================================= */
    const HelloeEngine = (() => {
      const CONTAINERS = new Set(['moov', 'trak', 'mdia', 'minf', 'stbl', 'edts', 'dinf']);
      const N_TAIL = 4;
      const SFI = {
        96000: 0, 88200: 1, 64000: 2, 48000: 3, 44100: 4, 32000: 5, 24000: 6,
        22050: 7, 16000: 8, 12000: 9, 11025: 10, 8000: 11, 7350: 12
      };
      const DEFAULT_TAG = 'HELLOESTUDIO_v1.1.0 lossless'.padEnd(64, ' ');
      const L = s => Uint8Array.from(s, c => c.charCodeAt(0) & 0xff);
      const S = (b, o, n) => String.fromCharCode(...b.subarray(o, o + n));

      const cat = arrs => {
        const n = arrs.reduce((a, b) => a + b.length, 0);
        const out = new Uint8Array(n);
        let o = 0;
        for (const a of arrs) { out.set(a, o); o += a.length; }
        return out;
      };
      const u32 = (b, o) => ((b[o] << 24) >>> 0) + (b[o + 1] << 16) + (b[o + 2] << 8) + b[o + 3];
      const u64 = (b, o) => u32(b, o) * 4294967296 + u32(b, o + 4);
      const u16 = (b, o) => (b[o] << 8) | b[o + 1];
      const be32 = v => Uint8Array.of((v / 16777216) & 255, (v >>> 16) & 255, (v >>> 8) & 255, v & 255);
      const be64 = v => cat([be32(Math.floor(v / 4294967296)), be32(v >>> 0)]);
      const box = (typ, body) => cat([be32(8 + body.length), L(typ), body]);

      function pceFrame(rate) {
        if (!(rate in SFI)) throw new Error(`Unsupported audio sample rate: ${rate} Hz`);
        const b = Uint8Array.from('a0a000400128006400000350000038'.match(/../g), h => parseInt(h, 16));
        b[1] = 0x80 | (SFI[rate] << 3);
        return b;
      }

      function parse(d, start, end) {
        const out = [];
        let o = start;
        while (o + 8 <= end) {
          let size = u32(d, o), hdr = 8;
          const typ = S(d, o + 4, 4);
          if (size === 1) { size = u64(d, o + 8); hdr = 16; } else if (size === 0) size = end - o;
          if (size < hdr || o + size > end) break;
          if (CONTAINERS.has(typ)) out.push({ typ, children: parse(d, o + hdr, o + size) });
          else out.push({ typ, payload: d.slice(o + hdr, o + size) });
          o += size;
        }
        return out;
      }

      const find = (b, t) => (b.children || []).filter(c => c.typ === t);
      const one = (b, t) => find(b, t)[0];
      const serialize = b => box(b.typ, b.children ? cat(b.children.map(serialize)) : b.payload);
      const handler = trak => S(one(one(trak, 'mdia'), 'hdlr').payload, 8, 4);
      const readBytes = async (file, a, b) => new Uint8Array(await file.slice(a, b).arrayBuffer());

      async function readMoov(file) {
        const size = file.size;
        let o = 0, moov = null, count = 0, frag = false;
        while (o + 8 <= size) {
          const h = await readBytes(file, o, Math.min(o + 16, size));
          let s = u32(h, 0);
          const typ = S(h, 4, 4);
          if (s === 1) s = u64(h, 8); else if (s === 0) s = size - o;
          if (s < 8) throw new Error('Broken or not an MP4 file');
          if (typ === 'moov') { moov = { off: o, size: s }; count++; }
          if (typ === 'moof' || typ === 'sidx') frag = true;
          o += s;
        }
        if (count !== 1) throw new Error('Not a valid MP4/MOV file');
        if (frag) throw new Error('Fragmented MP4 - re-export as a regular MP4');
        const buf = await readBytes(file, moov.off, moov.off + moov.size);
        const hdr = u32(buf, 0) === 1 ? 16 : 8;
        return { size, moovOff: moov.off, moovSize: moov.size, moov: { typ: 'moov', children: parse(buf, hdr, moov.size) } };
      }

      async function inspect(file) {
        const m = await readMoov(file);
        const info = {
          size: m.size, width: 0, height: 0, fps: 0, duration: 0, vcodec: '', acodec: '',
          rate: 0, channels: 0, patched: false, frag: false, ok: true, problem: ''
        };
        const mv = one(m.moov, 'mvhd');
        if (mv) {
          const p = mv.payload;
          const [ts, du] = p[0] === 1 ? [u32(p, 20), u64(p, 24)] : [u32(p, 12), u32(p, 16)];
          info.duration = ts ? du / ts : 0;
        }
        for (const trak of find(m.moov, 'trak')) {
          const h = handler(trak);
          const mdia = one(trak, 'mdia');
          const stbl = one(one(mdia, 'minf'), 'stbl');
          const entry = one(stbl, 'stsd').payload.subarray(8);
          const fourcc = S(entry, 4, 4);
          if (h === 'vide') {
            info.vcodec = fourcc;
            const tk = one(trak, 'tkhd').payload;
            info.width = Math.round(u32(tk, tk.length - 8) / 65536);
            info.height = Math.round(u32(tk, tk.length - 4) / 65536);
            const md = one(mdia, 'mdhd').payload;
            const [ts, du] = md[0] === 1 ? [u32(md, 20), u64(md, 24)] : [u32(md, 12), u32(md, 16)];
            const n = u32(one(stbl, 'stsz').payload, 8);
            if (du) info.fps = Math.round(n * ts / du * 100) / 100;
          } else if (h === 'soun') {
            info.acodec = fourcc;
            info.channels = u16(entry, 24);
            info.rate = u32(entry, 32) >>> 16;
            const sp = one(stbl, 'stsz').payload;
            const cst = u32(sp, 4), c = u32(sp, 8);
            if (!cst && c > N_TAIL) {
              let all = true;
              for (let i = c - N_TAIL; i < c; i++) if (u32(sp, 12 + 4 * i) !== 15) all = false;
              info.patched = all;
            }
          }
        }
        const bad = p => { info.ok = false; info.problem = p; };
        if (!info.vcodec) bad('No video track in this file');
        else if (!info.acodec) bad('No audio track - needs AAC audio');
        else if (info.acodec !== 'mp4a') bad(`Audio is ${info.acodec}, not AAC - re-export with AAC audio`);
        else if (!(info.rate in SFI)) bad(`Unsupported audio sample rate: ${info.rate} Hz`);
        else if (info.patched) bad('Already optimized');
        return info;
      }

      function tagUdta(text) {
        const data = box('data', cat([be32(1), be32(0), L(text)]));
        const ilst = box('ilst', box('\xa9too', data));
        const hdlr = box('hdlr', cat([new Uint8Array(8), L('mdir'), new Uint8Array(13)]));
        return { typ: 'udta', payload: box('meta', cat([new Uint8Array(4), hdlr, ilst])) };
      }

      function buildTail(m, tag = DEFAULT_TAG) {
        const moov = m.moov;
        const at = find(moov, 'trak').find(t => handler(t) === 'soun');
        if (!at) throw new Error('No audio track - needs AAC audio');
        const stbl = one(one(one(at, 'mdia'), 'minf'), 'stbl');
        const entry = one(stbl, 'stsd').payload.subarray(8);
        if (S(entry, 4, 4) !== 'mp4a') throw new Error('Audio is not AAC');
        const rate = u32(entry, 32) >>> 16;
        const frame = pceFrame(rate);

        const stsz = one(stbl, 'stsz');
        const cst = u32(stsz.payload, 4), count = u32(stsz.payload, 8);
        const sizes = [];
        for (let i = 0; i < count; i++) sizes.push(cst || u32(stsz.payload, 12 + 4 * i));
        if (count <= N_TAIL + 1) throw new Error('Audio track is too short');

        const co = one(stbl, 'stco') || one(stbl, 'co64');
        const is64 = co.typ === 'co64';
        const nChunks = u32(co.payload, 4);
        const offsets = [];
        for (let i = 0; i < nChunks; i++) offsets.push(is64 ? u64(co.payload, 8 + i * 8) : u32(co.payload, 8 + i * 4));

        const stsc = one(stbl, 'stsc');
        const ne = u32(stsc.payload, 4);
        const ents = [];
        for (let i = 0; i < ne; i++) ents.push([u32(stsc.payload, 8 + i * 12), u32(stsc.payload, 12 + i * 12), u32(stsc.payload, 16 + i * 12)]);
        const perChunk = [];
        ents.forEach(([first, spc, sdi], i) => {
          const last = i + 1 < ne ? ents[i + 1][0] - 1 : nChunks;
          for (let c = first; c <= last; c++) perChunk.push([spc, sdi]);
        });
        let left = N_TAIL;
        while (left) {
          const [spc, sdi] = perChunk[perChunk.length - 1];
          const take = Math.min(spc, left);
          left -= take;
          if (spc - take) perChunk[perChunk.length - 1] = [spc - take, sdi];
          else { perChunk.pop(); offsets.pop(); }
        }
        const tailSdi = ents[ents.length - 1][2];

        const newMdat = box('mdat', cat(Array(N_TAIL).fill(frame)));
        const newOff = m.size + 8;
        if (newOff > 0xFFFFFFFF && !is64) throw new Error('Files over 4 GB are not supported');
        offsets.push(newOff);
        perChunk.push([N_TAIL, tailSdi]);
        for (let i = count - N_TAIL; i < count; i++) sizes[i] = frame.length;

        stsz.payload = cat([stsz.payload.subarray(0, 4), be32(0), be32(count), ...sizes.map(be32)]);
        co.payload = cat([co.payload.subarray(0, 4), be32(offsets.length), ...offsets.map(o => is64 ? be64(o) : be32(o))]);
        const runs = [];
        perChunk.forEach(([spc, sdi], idx) => {
          const r = runs[runs.length - 1];
          if (!r || r[1] !== spc || r[2] !== sdi) runs.push([idx + 1, spc, sdi]);
        });
        stsc.payload = cat([stsc.payload.subarray(0, 4), be32(runs.length), ...runs.flatMap(r => r.map(be32))]);

        moov.children = moov.children.filter(c => c.typ !== 'udta');
        const vt = find(moov, 'trak').find(t => handler(t) === 'vide');
        if (!vt) throw new Error('No video track in this file');
        vt.children = vt.children.filter(c => c.typ !== 'udta').concat([tagUdta(tag)]);
        return cat([newMdat, serialize(moov)]);
      }

      async function patch(file, tag = DEFAULT_TAG) {
        const m = await readMoov(file);
        const tail = buildTail(m, tag);
        const at = m.moovOff + 4;
        return new Blob([file.slice(0, at), L('free'), file.slice(at + 4), tail], { type: 'video/mp4' });
      }

      return { inspect, patch };
    })();

    /* =========================================================================
       2. UI CONTROLLER, VIEW ROUTER & QUEUE ACTIONS
       ========================================================================= */
    (() => {
      const $ = s => document.querySelector(s);
      const jobs = [];
      const outName = n => n.replace(/\.[^.]+$/, '').replace(/_HD$/, '') + '_HD.mp4';
      const fmtSize = b => b >= 1e9 ? (b / 1e9).toFixed(2) + ' GB' : b >= 1e6 ? (b / 1e6).toFixed(1) + ' MB' : Math.round(b / 1e3) + ' KB';
      const fmtDur = s => { s = Math.round(s); return Math.floor(s / 60) + ':' + String(s % 60).padStart(2, '0'); };
      const esc = s => String(s).replace(/[&<>"]/g, c => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' }[c]));

      function toast(msg) {
        const t = $('#toast');
        t.textContent = msg;
        t.classList.add('on');
        clearTimeout(t._h);
        t._h = setTimeout(() => t.classList.remove('on'), 2600);
      }

      const ICON = {
        film: '<svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="1.7"><rect x="3" y="4" width="18" height="16" rx="3"/><path d="M3 9h18M3 15h18M8 4v16M16 4v16"/></svg>',
        check: '<svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="m5 12.5 4.5 4.5L19 7.5"/></svg>',
        warn: '<svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M12 8v5M12 16.5v.5"/><circle cx="12" cy="12" r="9"/></svg>',
        x: '<svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M6 6l12 12M18 6 6 18"/></svg>',
        download: '<svg viewBox="0 0 24 24" width="17" height="17" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M12 4v11M7.5 10.5 12 15l4.5-4.5"/><path d="M5 19h14"/></svg>'
      };
      const STATE = { ready: 'Ready', working: 'Aligning…', done: 'Ready to post', bad: 'Unsupported', error: 'Issue' };

      // ---------- Tab View Switching ----------
      const TITLES = {
        opt: 'HelloeStudio v1.1.0 · Crisp Uploads, Zero Limits',
        chk: 'Checker · HelloeStudio v1.1.0',
        how: 'How it works · HelloeStudio v1.1.0'
      };

      function showView(view) {
        document.querySelectorAll('.tab').forEach(x => x.classList.toggle('on', x.dataset.view === view));
        document.querySelectorAll('.view').forEach(v => v.classList.toggle('on', v.id === 'v-' + view));
        document.title = TITLES[view] || TITLES.opt;
        window.scrollTo({ top: 0, behavior: 'smooth' });
      }

      document.querySelectorAll('a[data-view]').forEach(a => {
        a.addEventListener('click', e => {
          e.preventDefault();
          showView(a.dataset.view);
        });
      });

      // ---------- Optimizer Queue ----------
      function triggerDownload(job) {
        if (!job.url) return;
        const a = document.createElement('a');
        a.href = job.url;
        a.download = outName(job.name);
        document.body.appendChild(a);
        a.click();
        a.remove();
      }

      async function addFiles(fileList) {
        const files = [...fileList].filter(f => /\.(mp4|mov|m4v)$/i.test(f.name) || f.type.startsWith('video/'));
        if (!files.length) {
          toast('MP4 or MOV files only');
          return;
        }
        for (const file of files) {
          const j = {
            id: Math.random().toString(36).slice(2, 10),
            name: file.name,
            file,
            state: 'ready',
            progress: 0,
            error: '',
            info: null,
            url: ''
          };
          jobs.push(j);
          try {
            j.info = await HelloeEngine.inspect(file);
            if (!j.info.ok) {
              j.state = 'bad';
              j.error = j.info.problem;
            }
          } catch (err) {
            j.state = 'bad';
            j.error = err.message || 'Could not read this file';
          }
        }
        toast(files.length === 1 ? 'Added 1 clip' : `Added ${files.length} clips`);
        renderQueue();
      }

      function renderQueue() {
        const q = $('#queue');
        const card = $('#main-card');
        card.classList.toggle('has-items', jobs.length > 0);
        $('#foot').hidden = jobs.length === 0;

        const ready = jobs.filter(j => j.state === 'ready' || j.state === 'error');
        const working = jobs.some(j => j.state === 'working');
        const doneCount = jobs.filter(j => j.state === 'done').length;

        const goBtn = $('#go');
        goBtn.disabled = !ready.length || working;
        goBtn.textContent = working ? 'Aligning…' : ready.length > 1 ? `Prepare ${ready.length} clips` : 'Prepare HD';

        $('#done-n').textContent = doneCount;
        $('#done-lbl').textContent = doneCount === 1 ? 'clip prepped' : 'clips prepped';
        $('#count').textContent = jobs.length ? `${jobs.length} ${jobs.length === 1 ? 'clip' : 'clips'}` : '';

        const step = !jobs.length ? 1 : working ? 2 : doneCount && !ready.length ? 3 : doneCount ? 3 : 1;
        document.querySelectorAll('#steps span').forEach(s => {
          const n = +s.dataset.s;
          s.classList.toggle('on', n === step);
          s.classList.toggle('past', n < step);
        });

        q.innerHTML = jobs.map(j => {
          const i = j.info;
          const chips = i ? [
            i.width && i.height ? `${i.width}×${i.height}` : '',
            i.fps ? `${i.fps} fps` : '',
            fmtSize(i.size),
            i.duration ? fmtDur(i.duration) : ''
          ].filter(Boolean).map(c => `<span class="chip">${c}</span>`).join('') : '';

          const thumbCls = (j.state === 'done' || (j.info && j.info.patched)) ? 'ok' : (j.state === 'bad' || j.state === 'error') ? 'bad' : '';
          const thumb = thumbCls === 'ok' ? ICON.check : thumbCls === 'bad' ? ICON.warn : ICON.film;
          const dlBtn = j.state === 'done'
            ? `<button class="btn light sm" data-act="dl" data-id="${j.id}">${ICON.download}<span>Download</span></button>`
            : '';
          const rmBtn = j.state !== 'working'
            ? `<button class="icon-btn" title="Remove" aria-label="Remove" data-act="rm" data-id="${j.id}">${ICON.x}</button>`
            : '';

          return `
            <li class="item">
              <div class="thumb ${thumbCls}">${thumb}</div>
              <div style="min-width:0">
                <div class="iname">${esc(j.name)}</div>
                <div class="chips">${chips}</div>
                ${j.error && !(j.info && j.info.patched) ? `<div class="err">${esc(j.error)}</div>` : ''}
                ${j.state === 'working' ? `<div class="bar"><i style="width:${Math.round(j.progress * 100)}%"></i></div>` : ''}
              </div>
              <div class="iact">
                <span class="pill ${j.info && j.info.patched ? 'done' : j.state}">${j.info && j.info.patched ? 'Already done' : (STATE[j.state] || j.state)}</span>
                ${dlBtn}
                ${rmBtn}
              </div>
            </li>
          `;
        }).join('');
      }

      $('#pick').addEventListener('click', () => $('#file-picker').click());
      $('#add-more').addEventListener('click', () => $('#file-picker').click());
      $('#file-picker').addEventListener('change', e => {
        if (e.target.files.length) addFiles(e.target.files);
        e.target.value = '';
      });

      $('#queue').addEventListener('click', e => {
        const btn = e.target.closest('[data-act]');
        if (!btn) return;
        const idx = jobs.findIndex(x => x.id === btn.dataset.id);
        if (idx < 0) return;
        if (btn.dataset.act === 'rm') {
          if (jobs[idx].url) URL.revokeObjectURL(jobs[idx].url);
          jobs.splice(idx, 1);
          renderQueue();
        } else if (btn.dataset.act === 'dl') {
          triggerDownload(jobs[idx]);
        }
      });

      $('#go').addEventListener('click', async () => {
        for (const j of jobs) {
          if (j.state !== 'ready' && j.state !== 'error') continue;
          j.state = 'working';
          j.progress = 0.5;
          renderQueue();
          try {
            const blob = await HelloeEngine.patch(j.file);
            j.url = URL.createObjectURL(blob);
            j.state = 'done';
            j.progress = 1;
            triggerDownload(j);
          } catch (err) {
            j.state = 'error';
            j.error = err.message || 'Patching failed';
          }
          renderQueue();
        }
      });

      $('#tiktok').addEventListener('click', () => {
        window.open('https://www.tiktok.com/tiktokstudio/upload', '_blank', 'noopener');
      });

      const mainCard = $('#main-card');
      const dropZone = $('#drop');
      ['dragenter', 'dragover'].forEach(ev => mainCard.addEventListener(ev, e => {
        e.preventDefault();
        dropZone.classList.add('over');
      }));
      ['dragleave', 'drop'].forEach(ev => mainCard.addEventListener(ev, e => {
        e.preventDefault();
        dropZone.classList.remove('over');
      }));
      mainCard.addEventListener('drop', e => {
        if (e.dataTransfer && e.dataTransfer.files.length) addFiles(e.dataTransfer.files);
      });

      // ---------- Checker View ----------
      async function inspectSingleFile(file) {
        const out = $('#chk-out');
        out.innerHTML = '<div class="result"><p class="muted" style="margin:0">Inspecting MP4 atoms…</p></div>';
        try {
          const i = await HelloeEngine.inspect(file);
          const chips = [
            i.width && i.height ? `${i.width}×${i.height}` : '',
            i.fps ? `${i.fps} fps` : '',
            fmtSize(i.size),
            i.duration ? fmtDur(i.duration) : '',
            i.acodec === 'mp4a' ? `AAC ${i.rate / 1000}kHz` : (i.acodec || 'no audio')
          ].filter(Boolean).map(c => `<span class="chip">${c}</span>`).join('');

          let title, sub, cls;
          if (i.patched) {
            cls = 'ok';
            title = 'Prepped by HelloeStudio ✓';
            sub = 'Good to upload to TikTok, provided this exact file has not been posted before.';
          } else if (i.acodec !== 'mp4a') {
            cls = 'no';
            title = 'Needs AAC audio';
            sub = 'Re-export your clip with an AAC audio track before running the patch.';
          } else {
            cls = 'no';
            title = 'Not prepped yet';
            sub = 'Head over to the Optimizer tab to generate an _HD.mp4 version.';
          }
          out.innerHTML = `<div class="result ${cls}"><h2>${title}</h2><p class="muted" style="margin:0 0 12px">${sub}</p><div class="chips">${chips}</div></div>`;
        } catch (err) {
          out.innerHTML = `<div class="result no"><h2>Couldn’t read clip</h2><p class="muted" style="margin:0">${esc(err.message || err)}</p></div>`;
        }
      }

      $('#chk-pick').addEventListener('click', () => $('#chk-file').click());
      $('#chk-file').addEventListener('change', e => {
        if (e.target.files[0]) inspectSingleFile(e.target.files[0]);
        e.target.value = '';
      });

      const chkDrop = $('#chk-drop');
      ['dragenter', 'dragover'].forEach(ev => chkDrop.addEventListener(ev, e => {
        e.preventDefault();
        chkDrop.classList.add('over');
      }));
      ['dragleave', 'drop'].forEach(ev => chkDrop.addEventListener(ev, e => {
        e.preventDefault();
        chkDrop.classList.remove('over');
      }));
      chkDrop.addEventListener('drop', e => {
        if (e.dataTransfer && e.dataTransfer.files[0]) inspectSingleFile(e.dataTransfer.files[0]);
      });

      // ---------- Share & Info Modal ----------
      $('#share-site').addEventListener('click', async () => {
        const text = 'HelloeStudio v1.1.0 — Local-first HD video prep';
        if (navigator.share) {
          try {
            await navigator.share({ title: 'HelloeStudio v1.1.0', text, url: location.href });
            return;
          } catch (e) {
            if (e && e.name === 'AbortError') return;
          }
        }
        toast('HelloeStudio v1.1.0 link ready');
      });

      const unlSheet = $('#unl-sheet');
      const openModal = () => { unlSheet.hidden = false; };
      const closeModal = () => { unlSheet.hidden = true; };

      $('#unl').addEventListener('click', openModal);
      $('#open-info-card').addEventListener('click', openModal);
      $('#unl-close').addEventListener('click', closeModal);
      unlSheet.addEventListener('click', e => { if (e.target === unlSheet) closeModal(); });

      document.addEventListener('keydown', e => {
        if (e.key === 'Escape') closeModal();
      });
    })();
  </script>
</body>
</html>
