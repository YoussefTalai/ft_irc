<h1 align="center">💬 ft_irc</h1>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B98-00599C?style=for-the-badge&logo=cplusplus&logoColor=white">
  <img src="https://img.shields.io/badge/TCP-sockets-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/poll()-non--blocking-orange?style=for-the-badge">
  <img src="https://img.shields.io/badge/42_mark-125%2F100-success?style=for-the-badge">
</p>

<p align="center">
An <b>IRC server</b> written from scratch in C++98. Real IRC clients (irssi, HexChat, WeeChat, <code>nc</code>) can connect, register, join channels, chat and manage channels with operator commands — all in <b>one process</b> with non-blocking I/O and <code>poll()</code>. Includes a bonus <b>bot</b>.
</p>

---

## 📑 Table of contents

- [Overview](#-overview)
- [Architecture](#-architecture)
- [Connection life cycle](#-connection-life-cycle)
- [Supported commands](#-supported-commands)
- [Channel modes](#-channel-modes)
- [Numeric replies](#-numeric-replies)
- [Timeouts and keep-alive](#-timeouts-and-keep-alive)
- [Bonus: the bot](#-bonus-the-bot)
- [Project structure](#-project-structure)
- [Getting started](#-getting-started)
- [What I learned](#-what-i-learned)

---

## 🔎 Overview

| Requirement | How it is done |
|:--|:--|
| Many clients at once, no threads, no fork | One `poll()` loop over every socket |
| Never block | All sockets set to `O_NONBLOCK` with `fcntl` |
| Partial messages | Each client has an input buffer; a command runs only when a full `\r\n` line arrived |
| Slow clients | Each client has an output buffer, flushed when `poll` reports `POLLOUT` |
| Password protected | Clients must send the right `PASS` before registering |
| Channels and operators | `JOIN`, `PRIVMSG`, `KICK`, `INVITE`, `TOPIC`, `MODE` |
| Standard compliant replies | Messages formatted like real IRC servers (`:server 433 * nick :Nickname is already in use`) |

---

## 🏗️ Architecture

```
       IRC clients (irssi, HexChat, nc …)
          │        │        │
          ▼        ▼        ▼
 ┌─────────────────────────────────────────────────────────┐
 │                       Server                            │
 │  listening socket  +  std::vector<pollfd>               │
 │                                                         │
 │  poll(3000 ms) ──▶ POLLIN on listener → NewConnection   │
 │                 ──▶ POLLIN on client  → RecieveMessage  │
 │                 ──▶ POLLOUT           → sendMessages    │
 │                 ──▶ timeout           → checkTimeout    │
 │                                                         │
 │  std::map<int, Client>          clients by socket fd    │
 │  std::map<std::string, Channel> channels by name        │
 └─────────────────────────────────────────────────────────┘
          │                                   │
          ▼                                   ▼
 ┌──────────────────┐                ┌──────────────────────┐
 │ Client           │                │ Channel              │
 │ nick / user / ip │                │ members, operators   │
 │ in / out buffer  │                │ invited list, topic  │
 │ register level   │                │ key, limit, +i / +t  │
 │ ping state       │                │ broadcastMessage()   │
 └──────────────────┘                └──────────────────────┘
```

---

## 🔁 Connection life cycle

```
connect ──▶ PASS <password> ──▶ NICK <nick> ──▶ USER <user> 0 * :<real name>
                                                    │
                                                    ▼
                                        001 Welcome … (registered)
                                                    │
                    JOIN / PRIVMSG / TOPIC / MODE / KICK / INVITE / PING
                                                    │
                                                    ▼
                                         QUIT  or  timeout → socket closed
```

- A client that sends any other command before registering gets `451 :You have not registered`.
- A wrong password gives `464 :Password incorrect`.
- A client whose unfinished input grows past 5120 bytes is treated as flooding and disconnected.

---

## 📜 Supported commands

| Command | Example | Description |
|:--|:--|:--|
| `PASS` | `PASS secret` | Server password (first step) |
| `NICK` | `NICK ytalai` | Set or change the nickname (checked for validity and uniqueness) |
| `USER` | `USER ytalai 0 * :Youssef` | Username and real name |
| `JOIN` | `JOIN #1337 [key]` | Join or create a channel (creator becomes operator) |
| `PRIVMSG` | `PRIVMSG #1337 :hello` / `PRIVMSG bob :hi` | Message a channel or a user |
| `TOPIC` | `TOPIC #1337 :Welcome` | Show or set the topic |
| `KICK` | `KICK #1337 bob :spam` | Remove a user from a channel *(operator)* |
| `INVITE` | `INVITE bob #1337` | Invite a user to a channel *(operator)* |
| `MODE` | `MODE #1337 +k pass` | Change channel modes *(operator)* |
| `PING` / `PONG` | `PING token` | Keep the connection alive |
| `QUIT` | `QUIT :bye` | Leave the server; channels are told |

---

## 🔐 Channel modes

| Mode | Effect |
|:--:|:--|
| `+i` / `-i` | Invite-only channel |
| `+t` / `-t` | Only operators can change the topic |
| `+k <key>` / `-k` | Channel password |
| `+o <nick>` / `-o <nick>` | Give / take operator rights |
| `+l <n>` / `-l` | Limit the number of members |

---

## 🔢 Numeric replies

Some of the replies the server sends:

| Code | Meaning |
|:--:|:--|
| `001` | Welcome (registration done) |
| `401` | No such nick / channel |
| `404` | Cannot send to channel |
| `411` / `412` | No recipient / no text to send |
| `431` / `432` / `433` | No nickname / erroneous nickname / nickname in use |
| `451` | You have not registered |
| `461` | Not enough parameters |
| `462` | Already registered |
| `464` | Password incorrect |
| `482` | You're not channel operator |

---

## ⏱️ Timeouts and keep-alive

`poll()` wakes up at least every 3 seconds, so the server can check every client:

| Situation | Action |
|:--|:--|
| Not registered after 180 s | Connection closed |
| Registered and silent for 180 s | Server sends `PING` |
| No `PONG` 180 s after the `PING` | `ERROR :Closing Link … (Ping timeout)` and close |

---

## 🤖 Bonus: the bot

`bonus/bot.cpp` is a separate program that connects to the server like a normal client.

| Feature | Detail |
|:--|:--|
| Registration | Sends `PASS`, `NICK DELYBOT`, `USER` automatically |
| Invitations | Joins a channel when someone `INVITE`s it |
| `!roll` | Answers with a random dice roll |
| `!joke` | Answers with a random programming joke |
| Keep-alive | Answers the server's `PING` |

---

## 📂 Project structure

```
ft_irc/
├── Makefile                  # ircserv + bonus (bot)
├── main.cpp                  # ./ircserv <port> <password>
├── server/
│   ├── Server.hpp / .cpp     # sockets, poll loop, accept, recv, send, timeouts
│   ├── Client.hpp / .cpp     # one connected user: buffers, identity, ping state
│   ├── Channel.hpp / .cpp    # members, operators, invites, topic, modes, broadcast
│   ├── authentication.cpp    # PASS / NICK / USER registration
│   ├── parsing.cpp           # split a raw line into command + parameters
│   ├── Commands.cpp          # JOIN, PRIVMSG, KICK, INVITE, TOPIC, MODE, QUIT…
│   ├── mode.cpp              # +o / -o and other mode helpers
│   └── GettersSetters.cpp
└── bonus/bot.cpp             # the bot client
```

---

## 🚀 Getting started

```bash
git clone git@github.com:YoussefTalai/ft_irc.git
cd ft_irc
make                 # builds ./ircserv
make bonus           # builds ./bot
```

Run the server:

```bash
./ircserv 6667 secret
```

Connect with `nc` (use `-C` so lines end with `\r\n`):

```bash
nc -C 127.0.0.1 6667
PASS secret
NICK ytalai
USER ytalai 0 * :Youssef Talai
JOIN #1337
PRIVMSG #1337 :Hello 1337!
```

Or with **irssi**:

```bash
irssi -c 127.0.0.1 -p 6667 -w secret -n ytalai
```

Start the bot:

```bash
./bot 127.0.0.1 6667 secret
# then in a client:  INVITE DELYBOT #1337   and type  !joke  or  !roll
```

---

## 💡 What I learned

- TCP sockets: `socket`, `bind`, `listen`, `accept`, `recv`, `send`
- I/O multiplexing with `poll()` and non-blocking file descriptors
- Designing a protocol state machine (registration levels)
- Reading an RFC (IRC, RFC 1459 / 2812) and matching real server behaviour
- C++98 class design: `Server`, `Client`, `Channel` with STL containers

---

## 👤 Author

**Youssef Talai** — [`ytalai`](https://profile.intra.42.fr/users/ytalai) · 1337 Khouribga
