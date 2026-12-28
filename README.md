# Lidl Filialen PWA (GitHub Pages + PWABuilder)

Gotowa paczka plików pod GitHub Pages dla listy 97 filii Lidla (z poprawionymi 5-cyfrowymi kodami pocztowymi `0xxxx`).

## Co zawiera paczka
- `index.html` — cała aplikacja (dane 97 sklepów, wyszukiwarka, Ulubione, Ostatnie, Ustawienia).
- `manifest.json` — konfiguracja PWA pod Androida / PWABuilder.
- `sw.js` — Service Worker (działanie offline).
- `icon-192.png` i `icon-512.png` — ikony aplikacji.

## Funkcje
- **Języki (w Ustawieniach):** Polski (PL) / Deutsch (DE)
- **Nawigacja:** przełącznik Google Maps / TomTom (`geo:0,0?q=...`)
- **10 stylów (w Ustawieniach):** Lidl Dark, Lidl Light, Apple (iOS Glass), Windows Vista Aero, Material You, Cyberpunk / Neon, Matrix Terminal, Retro 80s / Synthwave, OLED True Black, Paper / E-Ink.

## Jak wrzucić na GitHub Pages
1. Utwórz nowe repozytorium na GitHubie (np. `lidl-filialen`).
2. Wgraj wszystkie pliki z tego archiwum bezpośrednio do głównego folderu repozytorium.
3. Wejdź w **Settings → Pages → Build and deployment → Branch: `main` / `(root)` → Save**.
4. Po chwili aplikacja będzie dostępna pod adresem `https://<twoj-nick>.github.io/lidl-filialen/`.
5. Ten adres możesz wrzucić do **PWABuilder.com**, aby wygenerować gotowy plik `.apk`.
