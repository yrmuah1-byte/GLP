# Operation VALIANT SHIELD

Browser-based wargame screens for an AFROTC leadership lab (GLP). Cadets run a one-hour Taiwan Strait scenario across three stations:

| File | Station | What it does |
|---|---|---|
| `Cyber.html` | Cyber / SIGINT | Green-screen terminal. Runs the exercise clock, releases five encrypted intercepts on schedule, and lets cadets decrypt them (Caesar, Atbash, Vigenère, number substitution + ROT13, 8-bit binary). |
| `Intel.html` | Intelligence | Analyst dashboard with a 3D globe. Releases six intel alerts off Cyber's clock, shows adversary assets, and receives messages from Cyber. |
| `MSG_Master.html` | POC / Mission Support | Supply tracking and grading tool for the facilitators. |

## Running it

Open the HTML files in a browser, either directly or through a local server such as VS Code Live Server.

- **Same computer:** open `Cyber.html` and `Intel.html` in the same browser. They share the clock through `localStorage`; no setup needed.
- **Separate computers:** paste a Firebase Realtime Database config into the `firebaseConfig` block near the top of **both** `Cyber.html` and `Intel.html` (setup steps are in the comment above it). Every computer must use the same `EXERCISE_ROOM` string.

On the Cyber terminal, pick **LEAD** on one computer only — it starts and restarts the exercise clock. Other Cyber computers pick **FOLLOWER** and follow the lead's clock. Type `setrole` to change a station's role.

## Cyber terminal commands

| Command | Use |
|---|---|
| `help` | List commands |
| `ls` | List cipher names |
| `cat SIG-00X` | Show an intercept |
| `cat <cipher>` | Explain a cipher, e.g. `cat caesar` |
| `decrypt SIG-00X <cipher>` | Run a decryption |
| `exit` | Leave an active decryption |
| `ping INTEL "message"` | Send a message to every Intel screen |
| `exercise_restart` | (LEAD only) Restart the exercise |

Three wrong decrypt answers in a row lock that terminal for 10 seconds.

## Timeline

The scenario runs 57 minutes from the moment the LEAD Cyber terminal starts (T+0): intel alerts at T+4, 16, 20, 31, 42 and 50, with each COA deadline 7–12 minutes later. Facilitator materials (inject scripts, answer key, deadlines) are kept separately and are not part of this repository.
