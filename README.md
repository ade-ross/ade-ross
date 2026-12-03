# Alessandro De Rossi

Software developer trained at 42 Madrid Fundación Telefónica and previously at 42 Florence. I like both systems programming in C and C++ ([an IRC server](https://github.com/ade-ross/ft_irc), [a shell](https://github.com/ade-ross/minishell), [a raycasting engine](https://github.com/ade-ross/cub3D)) and building web apps end to end, alone and in a team: [Camagru](https://github.com/ade-ross/camagru), a photo-sharing app, and [ft_transcendence](https://github.com/ade-ross/ft_transcendence), a real-time multiplayer game where I built the authentication service in TypeScript.

**CV:** [English (PDF)](https://github.com/ade-ross/ade-ross/blob/main/CV_Alessandro_De_Rossi_EN.pdf) · [Español (PDF)](https://github.com/ade-ross/ade-ross/blob/main/CV_Alessandro_De_Rossi_ES.pdf)

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## Featured projects

### [ft_transcendence](https://github.com/ade-ross/ft_transcendence): Clash of Olympus

A server-authoritative 3D browser fighting game with ELO matchmaking and real-time play over WebSockets. Four NestJS services and a React + Three.js client behind one NGINX gateway, built in a team of five.

- **My part:** the auth service: JWT access and refresh tokens, Google OAuth, email verification, password reset and TOTP 2FA.
- Contributed to the NGINX TLS and rate-limiting setup.

`TypeScript` `NestJS` `PostgreSQL` `Docker` `NGINX` `WebSockets`

### [ft_irc](https://github.com/ade-ross/ft_irc)

An IRC server in C++98 with no external libraries. One process with non-blocking sockets and a single `poll()` loop serves every client. It supports channels, operators and the five channel modes, plus a moderation bot. Built with a teammate.

`C++98` `sockets` `poll()`

### [cub3D](https://github.com/ade-ross/cub3D)

A Wolfenstein-style raycasting engine: textured walls, doors and real-time movement. Pair project.

`C` `MiniLibX`

### [Camagru](https://github.com/ade-ross/camagru)

A photo-sharing web app with no framework: my own router on Node's `http` module, PostgreSQL and Docker Compose. Webcam or upload, overlays composited on the server, likes, comments with email notifications, and infinite scroll.

`Node.js` `JavaScript` `PostgreSQL` `Docker`

## Other projects

- **[minishell](https://github.com/ade-ross/minishell)**: a Bash-like shell in C with pipes, redirections, heredocs, quoting, variables, signals and builtins. Pair project.
- **[42-common-core](https://github.com/ade-ross/42-common-core)**: my other 42 common core projects, one folder each: libft, ft_printf, get_next_line, push_swap, pipex, so_long, philosophers, the C++ modules and Inception (Docker).
- **[LastSecondsLeft](https://github.com/ade-ross/LastSecondsLeft)**: a tiny Windows tray app in C# that shows a dramatic countdown when the laptop battery is about to die, then hibernates.
- **[MyBudgetPage](https://github.com/ade-ross/MyBudgetPage)**: a budget page that reads the CSV or Excel statements of any bank and runs entirely in the browser, built with Claude ([demo](https://ade-ross.github.io/MyBudgetPage/)).
- **[PersonalLanguageTutor](https://github.com/ade-ross/PersonalLanguageTutor)**: how I use an AI as my Spanish teacher, and the vocabulary page built from our lessons ([page](https://ade-ross.github.io/PersonalLanguageTutor/)).

## Contact

- **Email:** [alessandrodeross@gmail.com](mailto:alessandrodeross@gmail.com)
- **LinkedIn:** [linkedin.com/in/alessandro-de-rossi](https://www.linkedin.com/in/alessandro-de-rossi)
