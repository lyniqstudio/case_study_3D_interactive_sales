# LYNIQ STUDIO – 3D Maschinenbau Showcase (iFrame-Hosting-Paket)

Fertiges Produktionspaket zum Einbinden des interaktiven 3D-Kreiselpumpen-Showcases per `<iframe>` auf **https://lyniq-studio.de/**.

## Enthaltene Dateien

- `index.html` – Komplette eigenständige 3D-Anwendung (inkl. Three.js, GLSL-Partikelshader, League Spartan Font, Willkommensfenster & Link zu `https://lyniq-studio.de/projektanfrage/`)
- `favicon.svg` – LYNIQ-Icon
- `.nojekyll` – Für schnelles Hosting falls GitHub Pages genutzt wird
- `iframe-einbettungscode.html` – Kopierfertiger HTML/CSS-Snippet für WordPress / Elementor / CMS

---

## Option A: Direkt auf dem eigenen Webspace (WordPress / FTP) hosten – Empfohlen

1. Verbinde dich per FTP / Hosting-Dateimanager mit dem Webspace von `lyniq-studio.de`.
2. Lege im Hauptverzeichnis (`public_html/` bzw. WordPress-Root) einen neuen Unterordner an, z. B.:
   `/3d-showcase/`
3. Lade `index.html` und `favicon.svg` in diesen Ordner hoch.
4. Die Anwendung ist sofort erreichbar unter:
   `https://lyniq-studio.de/3d-showcase/`
5. Füge den Code aus `iframe-einbettungscode.html` als **Individuelles HTML (Custom HTML)** auf deiner gewünschten Unterseite ein.

---

## Option B: Kostenlos über GitHub Pages hosten & per iFrame einbetten

1. Neues öffentliches GitHub-Repository erstellen (z. B. `lyniq-3d-showcase`).
2. `index.html`, `favicon.svg` und `.nojekyll` hochladen.
3. Unter **Settings → Pages** den Branch `main` (`/ root`) aktivieren.
4. Im iFrame-Code als `src` die GitHub-Pages-URL eintragen:
   `https://<github-user>.github.io/lyniq-3d-showcase/`
