# Zwierz Tygodnia — Cute & Playful (Frontend + Backend)

## Co jest w paczce
- `public/` — piękny, responsywny frontend (gotowy do hostowania na Netlify).
- `server/` — backend (Express + SQLite + Discord OAuth) gotowy do wdrożenia na Render/Railway lub innej usłudze Node.js.
- `package.json` — definiuje skrypt `npm start` uruchamiający backend (w trybie lokalnym backend i frontend mogą być razem).

## Frontend (Netlify)
1. W Netlify utwórz nowe \"Site from Git\" lub przeciągnij zawartość folderu `public/` do deploya.
2. Jeśli Twój backend będzie hostowany pod innym adresem (np. https://moj-backend.example.com), ustaw `API_BASE` w `public/app.js` na ten adres (np. `const API_BASE = 'https://moj-backend.example.com'`). Możesz też stworzyć prosty proxy w Netlify, ale najprościej ustawić bezpośredni URL backendu.

## Backend (Render / Railway / VPS)
1. Zarejestruj aplikację w Discord Developer Portal, dodaj Redirect URI, np. `https://your-backend.example.com/auth/discord/callback`.
2. Utwórz plik `.env` (w Render/Secret env vars) z wartościami:
```
DISCORD_CLIENT_ID=twoj_client_id
DISCORD_CLIENT_SECRET=twoj_client_secret
DISCORD_CALLBACK_URL=https://your-backend.example.com/auth/discord/callback
SESSION_SECRET=jakis_tajny_klucz
```
3. W pliku `package.json` znajduje się skrypt `npm start`, który uruchamia `server/server.js`.
4. Pamiętaj o zapisie pliku bazy SQLite (`zwierz.db`) — w produkcji rozważ migrację na managed DB lub S3 do przechowywania zdjęć.

## Jak działa mechanizm jednego głosu
Backend przechowuje tabelę `votes` z unikatowym polem `discordId` — jeśli rekord dla danego `discordId` już istnieje, użytkownik nie może głosować drugi raz. Autoryzacja odbywa się przez Discord OAuth (zakres `identify`).

## Uruchomienie lokalne
1. `npm install`
2. `npm start`
3. Otwórz `http://localhost:3000`

---
Jeśli chcesz, mogę także:
- dodać proxy Netlify aby frontend i backend współdziałały pod tą samą domeną,
- dodać Dockerfile dla backendu,
- wprowadzić upload obrazów (drag & drop) i przechowywanie na S3 lub innej usłudze.
