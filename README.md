# brine

**Password storage done the boring, correct way — Argon2id — proven both ways in CI.**

Most credential-storage bugs are not exotic: a fast unsalted hash, a weak work
factor, or a verify that accepts the wrong password. `brine` wraps
[argon2-cffi](https://argon2-cffi.readthedocs.io/) in a small policy and proves,
on every push, that it does the right thing in both directions.

```
correct password  ─► verify ─► True                     → ACCEPT
wrong password     ─► verify ─► False                    → REJECT
tampered hash      ─► verify ─► False                    → REJECT
weak-parameter hash ─► needs_rehash ─► True              → FLAG (rehash on login)
md5 / sha1 / sha256 / plaintext ─► classify ─► insecure  → FLAG (migrate + burn)
Argon2id hash      ─► classify ─► secure                 → OK
```

## What it enforces

[`brine.py`](brine.py):

- **`hash_password`** — Argon2id at/above OWASP guidance (64 MiB memory, time
  cost 3, parallelism 4, 16-byte salt, 32-byte output). Every hash gets a unique
  salt, so identical passwords produce different hashes.
- **`verify`** — constant-time; a wrong password, a tampered hash and a
  malformed hash all return `False` (never throw, never accept).
- **`needs_rehash`** — `True` when a stored hash was made with parameters weaker
  than current policy, so you can transparently upgrade it on the user's next
  login.
- **`classify`** — labels an arbitrary stored credential `secure` or `insecure`,
  so a migration can find the md5/sha1/unsalted/plaintext rows that must be
  rehashed and purged.

## Run it

Requires Docker.

```bash
bash tests/run_hash.sh
```

Expected tail:

```
 brine password hashing: 12 passed, 0 failed
```

## Layout

```
brine.py              hash / verify / needs_rehash / classify, over argon2-cffi
tests/test_brine.py   the two-way proof
tests/run_hash.sh     runs it in a pinned Python image
.github/workflows/    CI: the hashing proof + shellcheck
```

## Limits (what this does and does not prove)

- **It is storage, not the whole auth story.** Correct hashing does nothing for
  weak passwords, credential stuffing, missing rate-limiting/lockout, or MFA.
  Pair it with a breach-password check (e.g. HIBP k-anonymity), throttling, and
  a second factor.
- **The parameters are a sensible 2024-era floor, not a universal answer.** Tune
  memory/time cost to your hardware and latency budget and re-measure; the point
  is that they are *adaptive and checked*, and `needs_rehash` lets you raise
  them later without a mass reset.
- **`classify` recognises common schemes heuristically.** It positively
  identifies Argon2/bcrypt/scrypt as secure and flags bare fast hashes and
  plaintext; an exotic custom format it does not recognise is treated as
  insecure on purpose (fail safe).
- **Pepper/secret-salt and KMS integration are out of scope** here — a real
  deployment may add a server-side secret the database alone cannot reveal.

## License

MIT — see [LICENSE](LICENSE).
