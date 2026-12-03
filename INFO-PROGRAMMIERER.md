# Info für den Programmierer: Habitat 2030 Intro

## Auftrag
Intro-Animation für die Startseite https://habitat2030.cle.sc/. Läuft bei jedem Seitenaufruf (entschieden, kein sessionStorage nötig).

## Einbau, kurz
1. `intro-addon.css` ans Ende von `css/app.css`.
2. `js/app.js`: alte `initIntroAnimation()` und ihren Aufruf löschen, Inhalt von `intro.js` einfügen oder nach `app.js` einbinden.
3. `header.php`, möglichst weit oben im `<head>`: `<script>document.documentElement.classList.add('js-intro');setTimeout(function(){document.documentElement.classList.remove('js-intro')},7000)</script>`
4. Versionsparameter `app.css` und `app.js` hochzählen, Cache leeren.

## Wichtig
- Kein neues HTML. Die Animation nutzt `.intro h1`, `.line-container`, `.line`, `.claim`.
- Das Intro startet sich selbst. Bleibt der alte Aufruf in `app.js`, läuft es doppelt.
- gsap und ScrollTrigger müssen vor dem Script laden (im Theme vorhanden).
- Schrift `neue-haas-grotesk-display` (Typekit) muss geladen sein, das Script wartet auf `document.fonts.ready`.
- Breakpoint mobil: `max-width: 767.98px`, wie im Theme.

## Änderungen an der bestehenden Seite
- Scroll-Effekt der Linie: Länge und Winkel werden bei jedem Resize neu berechnet.
- Scroll-Effekt der Linie startet auf allen Breiten bei scrollY 0 (vorher Desktop `top center-=200`), damit die Diagonale nach dem Intro nicht springt.
- Neue Desktop-Diagonale nach Zielbild (Start unter "Habitat", Ende über "2030", ca. 28°), berechnet in `lineGeometry` (intro.js).
- Mobil neues Layout: Intro 100svh, Habitat oben, Claim und Button unten links, 2030 unten rechts.

## Logo-Verhältnis (Stand v2, 2026-11-30)
- Desktop (ab 768 px): Schrift `7.3vw`, Strichstärke `0.573vw`, Randlinien `top/bottom: 35%`. Das Theme setzt `.text-xx-large` mit `!important`, deshalb `!important` im Override.
- Mobil: Schrift `16vw`, Strichstärke `1.28vw`, `2030` ohne rechten Innenabstand (Theme setzt mobil `padding-right: 3 gap !important` auf alle h1), Abstand Claim zu Button `1.5rem`.

## Verhalten
- `prefers-reduced-motion`: kein Intro, Endzustand sofort.
- Resize oder Drehen während des Intros: Abbruch, Sprung in den Endzustand.
- Scroll während des Intros gesperrt, endet automatisch.

## Bitte testen
- Safari, Firefox, iOS, Android (nicht geprüft)
- Gerät drehen, Browser-Zoom, Windows-Scrollbar
- Tablet hochkant, 320 px mit neuem Mobil-Layout
- Ausfall von gsap: Fallback im Inline-Script entfernt `js-intro` nach 7 s (ungetestet, bitte prüfen).

## Offen, nicht Teil des Intros
- Link im Claim zeigt auf `habitat2030.local/mitmachen/` statt auf die Live-Domain.
- Randlinien mobil (`top/bottom: 44%`) nach Augenmaß, von Mark abgenommen.

## Dateien
`intro.js`, `intro-addon.css`, `preview.html` (Teststand, lokal per `python3 -m http.server`), `README.md` (Details), `CHANGELOG.md` (Fehlerprotokoll).

## v3 (2026-12-03)
- `intro-addon.css` enthält zwei neue Blöcke: Desktop-Intro 100svh, Menü-Icon-Strich wie Intro-Linien. Nur CSS, kein neues HTML, `intro.js` unverändert.
- Die Live-app.css (v1.4) enthält schon das Addon v1. Das neue Addon ans Ende hängen bzw. das alte ersetzen.
- Menü-Icon wird damit größer (1920: 88 × 55 px statt 53 × 33 px), mobil kleiner (375: 38 × 24 px). Bitte Tippfläche auf dem Handy prüfen.
