# Vault Web chat

Vault Web uses HTTP to discover conversations, look up device public keys and
load message history. STOMP over the `/ws-chat` WebSocket endpoint, with a
SockJS fallback, delivers new messages and status updates in real time.

## Message flow

1. The browser signs in, registers a chat device and publishes its public key.
2. It loads the current participant device list. The sender encrypts the
   message for each intended device using the process described in the
   [E2EE guide](e2ee/01-basic-ecdh/README.md).
3. The browser authenticates its STOMP connection with the Vault Web access
   token in the `CONNECT` frame. It sends a private message to
   `/app/chat.private.send` or a group message to `/app/chat.send`.
4. The server validates the sender and conversation, stores the encrypted
   payload and message metadata, and delivers an event to the participants.
5. Each recipient browser decrypts the entry addressed to its device. History
   loaded over HTTP uses the same device-specific payloads.

## Devices and old messages

Each browser profile has its own local identity. Sign in and open chat on a new
profile so senders can discover its public key for future messages. A device
that did not receive a ciphertext when a message was sent can show **Encrypted
message** in history. Preserve browser data when you still need that device's
history.

## Privacy boundaries

Encrypted messages keep their text out of the stored server payload. The server
can see routing and timing metadata and supplies the public device directory.
The current scheme relies on the integrity of the directory and the delivered
web client. Keep TLS enabled and limit access to the portal and its deployment.
See the [E2EE limitations](e2ee/01-basic-ecdh/README.md#10-limitations-and-threat-model-v1).

## Diagnose delivery issues

- If history loads but live updates stop, check that the reverse proxy routes
  `/ws-chat` to Vault Web and supports WebSocket upgrades and SockJS requests.
- If a new device cannot open older messages, send a new test message after
  both participants have opened chat. Check whether the new message decrypts.
- When collecting logs, include timestamps and status codes and omit tokens,
  private keys and message contents.

Implementation references: [WebSocket configuration](https://github.com/Vault-Web/vault-web/blob/main/backend/src/main/java/vaultWeb/config/websocket/WebSocketConfig.java),
[chat controller](https://github.com/Vault-Web/vault-web/blob/main/backend/src/main/java/vaultWeb/controllers/ChatController.java),
and [chat service](https://github.com/Vault-Web/vault-web/blob/main/backend/src/main/java/vaultWeb/services/ChatService.java).
