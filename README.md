# TCP-lite

A lightweight, TCP-like reliable transport protocol implemented over UDP in C++.

## Overview

TCP guarantees ordered, reliable delivery over IP; UDP is connectionless and guarantees neither. TCP-lite explores the middle ground: building reliability mechanisms — sequencing, acknowledgements, and retransmission — on top of UDP sockets, including a Chord-style peer component.

## Structure

- `Network_main.cpp` — entry point
- `ClientSocket.cpp`, `ServerSocket.cpp`, `udpsocket.cpp` — socket layer
- `handler.cpp`, `server.cpp` — protocol handling
- `chord.cpp` — peer overlay component

## Tech stack

C++, POSIX sockets.

---

Built by [Anubhav Jindal](https://anubhavjindal.com). More projects at [anubhavjindal.com](https://anubhavjindal.com).
