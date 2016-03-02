## Content
This page describes every packet transmitted between the client and the server, in every part of the application.

## Goal
This page serves as a reference for the communications, so that if a developer has to rewrite a part of code that modify the client/server communication, he can refers to this page.
This documentation would be hard to write in the code because that will make the code too verbose.

## Structure
The packets are listed here by their headers. A packet header is an constant of the enumeration `TransferType`.
Each header has an associated context, expected data following the header in the packet and a direction (server->client, client->server or both).

The packets are also split into several categories, depending on their contexts.

## Packets

### Chat
- `CHAT_PLAYER_IP`
  - **Context:** Used in pre-chat communications (getting the addresses and ports)
  - **Client -> server data (effectively start a chat from caller to callee):**
    - `std::string` the name of the caller
    - `std::string` the name of the callee
    - `sf::Uint16` the port of the caller
  - **Server -> client data (server response to caller):**
    - `sf::Uint32` the address of the callee
  - **Server -> client data (server to callee):**
    - `sf::Uint32` the address of the caller
    - `sf::Uint16` the port of the caller
    - `std::string` the name of the callee
    - `std::string` the name of the caller