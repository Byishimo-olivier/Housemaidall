# End-to-End Encryption (E2EE) — Implementation & Test Steps

## Summary
- Messages are now encrypted client-side using TweetNaCl / nacl.box pattern (X25519 / XSalsa20-Poly1305-like construction).
- Each user has a persistent public key uploaded to the server and stored in `users.public_key`.
- Messages store an encrypted payload JSON (ciphertext + nonce + ephemeral public key) in the existing `messages.content` text column.
- The server never decrypts message contents; `conversations.last_message` is set to `[Encrypted message]` and notifications do not include plaintext.

## Design choices
- Cryptography: `crypto_box_easy` (libsodium) with a per-message ephemeral keypair so recipient can open using their private key.
- The server acts as a store-and-forward relay only and keeps only ciphertext; clients hold private keys (localStorage by implementation).

## Files changed (high level)
- Backend
  - Added `users.public_key` column (Flyway migration V7__add_user_public_key.sql)
  - Added endpoints: `PUT /api/users/me/public-key` and `GET /api/users/{id}/public-key`
  - Conversation service: no plaintext previews stored; notifications do not contain message bodies.

- Frontend
  - `src/services/crypto.js` — libsodium wrapper: key generation, encrypt/decrypt helpers
  - `src/services/messages.js` — encrypt before send; decrypt after fetch
  - `src/pages/messages/*` — small UI for viewing/regenerating public key and to display decrypted messages

## How to test locally
1. Backend
   - Build and run the backend (Flyway will run migrations):
     mvn -DskipTests package && java -jar target/maid-recruiting-0.0.1-SNAPSHOT.jar

2. Frontend
   - Install dependencies and start the dev server:
     cd frontend/housemaid
     npm install
     npm start

3. Steps
   - Create two test users (A and B) or use two different browser profiles.
   - In each browser, navigate to `Messages` once to trigger key generation/upload (or open the Key modal and confirm a public key is shown).
   - Ensure you are logged in and your session token is stored in `localStorage` (the client will use this token to establish a WebSocket connection).
   - From user A, start a conversation with user B and send a message.
   - Verify in the server DB that `messages.content` contains a JSON object (ciphertext, nonce, ephemeralPublicKey) — not plaintext.
   - When user B opens the conversation, the message should be decrypted and displayed in the UI.
   - Verify `conversations.last_message` shows `[Encrypted message]` and notifications do not contain message body text.

## Security notes & limitations
- Private keys are stored in `localStorage` (not ideal for production); for stronger protection, use secure storage (OS keychain, WebCrypto-backed IndexedDB, etc.).
- There is no group chat support — scheme assumes 1:1 conversations.
- Key revocation/rotation: regenerating keys will invalidate previous ability of others to send to you unless they fetch the new public key.
- No forward secrecy beyond per-message ephemeral keys (messages encrypted with ephemeral+recipient static key); to achieve robust Signal-like features would require a full double ratchet protocol.

## Next steps / test automation
- Add unit tests for `crypto.decryptPayloadIfPossible` and message send/receive flows.
- Add E2EE integration test (end-to-end in staging) verifying database stores ciphertext only and clients can decrypt.

If you want, I can:
- Add unit tests for the new crypto helpers (Jest) and an integration test scenario.
- Move private key storage from `localStorage` to a more secure option.
