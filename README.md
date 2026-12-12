# ft_irc

> IRC server in C++98 — non-blocking sockets, channels, operators and modes, plus a bonus bot. 1337/42 project.

![42](https://img.shields.io/badge/1337-42%20Network-00babc?style=flat-square) ![Language](https://img.shields.io/badge/language-C%2B%2B98-blue?style=flat-square) ![Mark](https://img.shields.io/badge/mark-125%2F100-success?style=flat-square)

## About

An **IRC server** written in C++98 that real IRC clients can connect to. All clients are handled in one process with non-blocking I/O.

## Features

- Authentication with `PASS`, `NICK`, `USER`
- Channels: `JOIN`, `PRIVMSG` to users and channels, `QUIT`
- Operator commands: `KICK`, `INVITE`, `TOPIC`, `MODE`
- Channel modes (invite-only, topic lock, key, operator, user limit)
- **Bonus:** a bot client (`bonus/bot.cpp`)

## Build & run

```bash
make
./ircserv <port> <password>

# connect with any IRC client, e.g.
nc localhost <port>

# bonus bot
./bot <server_ip> <port> <password>
```

## Author

**Youssef Talai** — [`ytalai`](https://profile.intra.42.fr/users/ytalai) at 1337 Khouribga
