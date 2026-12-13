# Impostor

Imprezowa gra w skojarzenia: wszyscy znają hasło oprócz impostora. Skojarzenia padają na głos, aplikacja tylko rozdaje karty, ustala kolejność i liczy głosy.

## Struktura

- `packages/game` – logika gry (typy, losowanie ról, maszyna stanów, głosy, punkty) i protokół Socket.IO, wspólne dla frontu i serwera
- `apps/web` – Next.js 16 + shadcn/ui; tryb lokalny działa w całości w przeglądarce
- `apps/api` – NestJS 12 + Socket.IO + Prisma 7 (PostgreSQL); pokoje online w pamięci, w bazie konta, paczki słów i historia gier

## Uruchomienie

```bash
pnpm install
cp apps/api/.env.example apps/api/.env        # uzupełnij DATABASE_URL i JWT_SECRET
cp apps/web/.env.example apps/web/.env.local

pnpm db:up        # Postgres w Dockerze (albo własny serwer w DATABASE_URL)
pnpm db:migrate   # tabele
pnpm db:seed      # oficjalna paczka z wbudowanej listy słów
pnpm dev          # web :3000, api :4000
```

Bez bazy też da się grać: tryb lokalny i pokoje online użyją wbudowanej listy słów.

## Logowanie

OAuth przez Discord i Google, bez własnych haseł. Przycisk danego dostawcy pojawia się, gdy w `apps/api/.env` są jego `CLIENT_ID` i `CLIENT_SECRET`. Adresy zwrotne do wpisania w konsoli dostawcy:

- `http://localhost:4000/auth/discord/callback`
- `http://localhost:4000/auth/google/callback`

Admina nadaje się skryptem, po pierwszym zalogowaniu (id użytkownika albo Discord/Google ID):

```bash
pnpm --filter api admin:add <id>
```

## Testy

```bash
pnpm test   # reguły gry
```

## Deploy

Push na `master` uruchamia deploy w Deployerze (projekt `impostor`), który buduje obrazy na serwerze z [`docker-compose.yml`](docker-compose.yml). Zmienne z [`.env.example`](.env.example) ustawia się w panelu. `tools` przy każdym starcie robi migracje i seed oficjalnej paczki. Backupy bazy idą codziennie o 02:00 UTC do R2, zaszyfrowane kluczem age.

Domeny w panelu:

- `impostor.mudzyn.xyz` → `web:3000`
- `impostor-api.mudzyn.xyz` → `api:4000`

Adresy publiczne są wbudowywane w front przy buildzie, po zmianie `WEB_URL` albo `API_URL` potrzebny jest nowy deploy.

Adresy zwrotne OAuth na produkcji:

- `https://impostor-api.mudzyn.xyz/auth/discord/callback`
- `https://impostor-api.mudzyn.xyz/auth/google/callback`

Admin na serwerze:

```bash
docker run --rm --network impostor_db \
  --env-file <(docker inspect impostor-tools-1 -f '{{range .Config.Env}}{{println .}}{{end}}') \
  $(docker inspect impostor-tools-1 -f '{{.Config.Image}}') pnpm admin:add <id>
```

Backup na żądanie i odtworzenie (klucz prywatny age tylko lokalnie):

```bash
docker exec impostor-backup-1 backup.sh now
age -d -i key.txt impostor-YYYYMMDD-HHMMSS.dump.age | docker exec -i impostor-db-1 pg_restore -U impostor -d impostor --clean
```

Pokoje online żyją w pamięci API, więc deploy przerywa trwające gry.
