# December Security Notes

My lab notebook for a month of small security projects.

## Dec 2, 2026 — Day 1: Where I'm starting

What I've already done:
- Built a password strength checker in Python
- Built a port scanner that checks one port on my own machine
- Finished OverTheWire Bandit levels 0–3
- Finished TryHackMe Pre-Security module 1

## Things I want to be able to say by summer


## Dec 2, 2026 — Day 2: Port scanner, now with a list

What I built:
- Upgraded my port scanner to check a list of 9 common ports on localhost

What I learned:
- Each port needs its own fresh socket. One socket can only make one connection, so creating, knocking and closing all go inside the loop.
- Only indented lines repeat in a for loop.
- Ports 135 and 445 were open on my laptop. They are Windows' own services, so that is normal.
- A new laptop needs Git's user.name and user.email set before it will commit.
