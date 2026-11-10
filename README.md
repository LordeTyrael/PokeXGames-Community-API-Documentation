# PokeXGames — Community API & Scraper Documentation

PokeXGames exposes a JSON web API on the same host its game client uses for account and community data. As of **10/11/2026**, `pxgscraper.py` pulls **24,171 records** in 112 requests over ~4 minutes.

## 1. The Scraper

`pxgscraper.py` — one file, 189 lines, **standard library only**. No `pip install`, no config module, no database. Logs in once, walks every category/world, writes a single JSON file.

```
set PXG_EMAIL=you@example.com
set PXG_PASSWORD=yourpassword
python pxgscraper.py
```

| Flag | Effect |
|------|--------|
| `--out PATH` | Output file (default `pxg-<timestamp>.json`) |
| `--worlds wind,ocean` | Subset of worlds; `Global` also accepted |
| `--skip-pokemons` | Rankings only (98 requests instead of 112) |

Overridable through the environment: `PXG_API_URL`, `PXG_API_KEY`.

Pacing is a random 0.8–1.6 s between requests. A full run is deliberately ~4 minutes — back-to-back requests get the account rate-limited (429), and the backoff retries end up slower than just spacing them out. Only **transient** failures retry: 429, 5xx, timeouts, connection errors. Any other 4xx fails immediately, so a wrong password is one attempt, not three.

## 2. The APIs

| Method | Path | Returns |
|--------|------|---------|
| `POST` | `/api/login` | Sets the session cookie. Body: `{"username", "password"}` |
| `GET` | `/api/loggedin` | Confirms the cookie took. Login alone is not proof |
| `GET` | `/api/community/highscores/{category}/{world}` | Exactly **100** entries |
| `GET` | `/api/community/pokemons/{world}` | 907–1,049 entries |

Two hosts, both live, same credentials and same key:

```
WEBSITE_URL           = https://access-main.loginto.me
INTERNAL_WEBSITE_URL  = https://access-secondary.loginto.me
```

**Categories (7):** `level`, `achievementpoints`, `pokelogpoints`, `fishing`, `officialwins`, `likes`, `catches`

**Worlds (14):** Global, `wind`, `aurora`, `ocean`, `emerald`, `gold`, `cosmic`, `steel`, `omega`, `lunar`, `rainbow`, `magma`, `obsidian`, `snow`

**Global is the empty world name**, so its URL ends in a trailing slash — `/api/community/highscores/level/`. The word is not accepted in any form: `global` and even `Global` both return **404**. The scraper maps `--worlds global` to the empty string for this reason.

## 3. The X Key

```
f87d8265e02127171cc1d0a6e333275c595e0c55
```

Sent as `X-Requested-With`. It is a **static per-build key, not a session token** — identical for both hosts and identical across logins. That is why it can live in a secrets store.

It is **absent from `pxgme.exe`** entirely — no copy of the value exists in the binary. The C++ layer only receives it as a parameter; the string itself is supplied from Lua, in `assets/modules/gamelib/gameweb.klua`.

Finding it is a trap. The constant pool contains no standalone 40-hex string — only `"onSelectIp-f87d8265e02127171cc1d0a6e333275c595e0c55"`, one fused literal. LuaJIT constant-folds `"onSelectIp-" .. KEY` at compile time, so a static scan sees the event-name prefix and reads straight past the key. Static analysis alone cannot recover this value; it has to be observed at runtime.

The key rotates with the client build. The server checks it as an **exact match** — not a format check. Verified 10/11/2026: 40 zeroes, 40 `a`s, a 10-char truncation, and even the correct key plus one trailing character all fail identically with **400**. Omitting the header entirely also fails with 400.

That gives a clean diagnostic split:

| Status | Meaning |
|-------:|---------|
| `400` | `X-Requested-With` wrong, malformed, or missing |
| `401` | Key accepted, credentials wrong |
| `200` | Both good |

So a sudden wall of 400s after a client update means the key rotated; 401s mean the password is wrong. The two failures never overlap.

## 4. The User Agent

```
Luna (PokeXGames 200; Windows x86_64)
```

Built from the format string `Luna (%s %s; %s %s)` at `0x140fd09b6`, with four arguments:

| Slot | Value | Source |
|------|-------|--------|
| App | `PokeXGames` | app struct `+0x18` |
| Build | `200` | app struct `+0x58`; also `-> Build: 200` in the client log |
| OS | `Windows` | hardcoded in `FUN_14045b770` (falls back to `Android`) |
| Arch | `x86_64` | hardcoded in `FUN_14045ae60` |

One xref, in `FUN_1403f2470`. The formatter itself (`RVA 0xB8E050`) is **shared** — it also builds the console banner `%s - %s (%s %s)`, so a hook must filter on the literal `Luna (` or it catches both.

## 5. The Client

`pxgme.exe` is an OTClient derivative. It builds its web headers from Lua, in `gameweb.klua`, calling `setRequestHeaderField` on a session created with `g_gameWeb:newSession`. Header *names* are string literals; the values are variables resolved at call time.

Full set, captured live:

| Header | Value |
|--------|-------|
| `Origin` / `Referer` / `User` | `base_url` — all three echo the API host |
| `User-Agent` | `Luna (PokeXGames 200; Windows x86_64)` |
| `X-Requested-With` | the build key from section 3 |
| `Content-Type` | `application/json;charset=utf-8` |
| `Accept` | `application/json, text/plain, */*` |
| `Connection` | `keep-alive` |

`Connection: keep-alive` is the one header most hand-rolled clients omit. Everything above was recovered by hooking three RVAs in `pxgme.exe` with Frida:

```
0xB8E050   shared sprintf-style formatter   -> User-Agent
0x3F2470   HTTP header setup (C++)          -> header block
0xAEB410   setRequestHeaderField (Lua)      -> key/value pairs
```

Arguments to `0xAEB410` are `std::string` objects, not `char*` — libstdc++ layout, data pointer at `+0`, size at `+8`. Decoding them as C strings silently returns garbage.

Hooking `ws2_32!send` yields nothing useful: the API is HTTPS, so the wire bytes are ciphertext by the time they reach the socket.

## 6. What It Returns

One JSON file, flat and pandas-friendly:

```
{
  "timestamp": "2026-11-10 10:49:51",
  "rankings": [{"category": "level", "world": "Global", "data": [...]}],
  "pokemons": [{"world": "Global", "data": [...]}]
}
```

A full run (10/11/2026) produced **3.7 MB / 24,171 records**:

| Block | Entries | Records | Notes |
|-------|--------:|--------:|-------|
| `rankings` | 98 | 9,800 | 7 categories × 14 worlds, 100 rows each |
| `pokemons` | 14 | 14,371 | one per world, 907–1,049 rows |
| **Total** | **112** | **24,171** | |

Ranking records are capped server-side at exactly 100 — that is all the endpoint will ever give, on any world. Sample rows:

```
{"id": 7361377, "avatar": "quest35", "value": 621, "world": "obsidian", "clan": "raibolt", "name": "I Monstro I"}

{"id": 1, "name": "bulbasaur", "value": 71101, "shiny": 0}
```

Cross-check worth knowing: the `Global` Pokémon snapshot equals the sum of the 13 individual worlds **exactly** — 0 mismatches across 1,049 entries. The API is internally consistent, and a complete run loses nothing.
