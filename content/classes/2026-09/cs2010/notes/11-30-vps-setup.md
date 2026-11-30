---
title: "cs2010 Notes: 11-30 Virtual Server"
date: "2026-11-28"
---

I tried to set up an Azure server and failed last week.

There may be a path to using Azure student credits through containers,
but that's moderately out of scope, so we'll try an alternative.

Long version: https://homework.quest/classes/2026-09/cs2010/setup-vps-agent/

One provider that *does* provide free virtual servers: Oracle

One that definitely provides free credits for new accounts: AWS

And the right way to do this - just use a commodity provider:

- https://www.interserver.net/ (2GB RAM @ $3/month)
- https://www.ovhcloud.com/ (8GB RAM @ $7/month)

At interserver:

- Sign in
- Order VPS
- Premium VPS, New Jersey, 1 slice, OS Template, Debian 13 or Ubuntu 26.04
- Root password: Copy it. This password is dangerous and we need to fix it.
- Copy name: vps3887650.trouble-free.net
- Takes about 10 minutes to get set up.

# Fix that Root Password

- Set up a user account, with passwordless sudo

# Set Up DNS

https://www.duckdns.org/

# Set up OpenCode

- Run the command on the server

# Set Up Nginx

- Ask OpenCode to do it

# Set Up Hermes Agent

- Run the command on the server

# Set Up ntfy on phone

...
