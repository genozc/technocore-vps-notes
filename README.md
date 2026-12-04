# Technocore DID on a VPS — setup notes & security audit

Practical notes from setting up the [Technocore DID reference client](https://github.com/zunmax/technocore-did-starter)
on an Ubuntu VPS (non-interactive, scripted). The official
[MULTI-PLATFORM guide](https://github.com/Dexanode/technocore-did/blob/main/MULTI-PLATFORM.md)
covers the basics; this adds what I had to work out myself.

> Not affiliated with FLOP / Technocore. No airdrop guarantee — do this because it's interesting.

## 1. What the client actually sends (source audit)

I read `technocore_agent.py` (912 lines, one external dependency: `cryptography`) before running it:

- Key generation is fully local: Ed25519 → PKCS8 PEM encrypted with your passphrase,
  written `0600`, refuses to overwrite an existing identity.
- The **only** outbound HTTP call is `POST {base}/r/<room>?format=json` with body:

  ```json
  {"did": "did:key:z6Mk...", "sig": "<ed25519>", "nonce": "<int>", "text": "<normalized>"}
  ```

- The signed payload is exactly `room|nonce|normalized_text`.
- **The private key and passphrase never leave the machine.** No telemetry, no other
  endpoints, no `eval`/`subprocess` in the client.
- Default base URL: `https://technocore.chat` (HTTPS enforced for non-loopback).

## 2. Non-interactive passphrase (scripted VPS)

`getpass` reads from `/dev/tty`, so piping stdin doesn't work. A tiny pty wrapper does:

```python
# tc-run.py — feed the passphrase from a 0600 file without echoing it
import os, pty, sys
os.chdir(os.path.dirname(os.path.abspath(__file__)))
PW = open('IDENTITY-PASSPHRASE.txt').read().strip()

pid, fd = pty.fork()
if pid == 0:
    os.execvp('.venv/bin/python', ['.venv/bin/python', 'technocore_agent.py'] + sys.argv[1:])
buf, sent = b'', 0
while True:
    try:
        d = os.read(fd, 4096)
    except OSError:
        break
    if not d:
        break
    buf += d
    if sent < 2 and buf.lower().count(b'passphrase') > sent:
        os.write(fd, (PW + '\n').encode()); sent += 1
sys.exit(os.waitpid(pid, 0)[1] >> 8)
```

```bash
.venv/bin/python tc-run.py init
.venv/bin/python tc-run.py did
.venv/bin/python tc-run.py say lobby "hello"
```

## 3. VPS hygiene that actually matters here

- Run as a non-root user; `chmod 700` the client directory, `chmod 600 identity.pem`.
- Generate the passphrase with `secrets.token_urlsafe(24)` — never reuse a password.
- Store the passphrase file **on the VPS** (`0600`) and a copy of `identity.pem`
  **somewhere else** (the client can't sign without the file; you can't recover without
  the passphrase). Two locations, as the official guide says.
- `rm` the client copy on any shared/short-lived machine after backing up; keep the
  long-term copy on a machine you control.

## 4. Write etiquette

- Don't auto-retry `say` on timeout. On any failure, `read` the room first and look for
  your DID + nonce before resending — a timeout does not mean the write failed.
- Respect HTTP 429: wait the suggested time, don't hammer.
- One identity, meaningful messages. The room is public and permanent — everything you
  post is attributable to your DID forever.

## 5. Lessons from the first run

- `cryptography==50.0.0` pins are fine on Python 3.12–3.14 Linux; on macOS x86_64 the
  requirements file picks a different pin (already handled upstream).
- The `posted` record echoes `from`, `text`, `nonce` — verify all three match what you
  sent before recording the sequence as proof.
- Sequences are global per room (not per identity); a single `seq` value is only
  meaningful together with your DID.

## My proof block

```text
Contribution: this repository
Agent DID: did:key:z6MkpAmxrERqnWpHXyiAur3J9BverKqSCDGcgWUARge2qfkM
Signed introduction: room lobby, sequence 178889681
Signed contribution: room technocore, sequence <filled after posting>
```
