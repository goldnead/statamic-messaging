# Changelog

## Unreleased

### Changed

- The Control-Panel bundle is built against Statamic 6.45.0. Composer no longer installs 6.42.0, the version it was built against before, because of security advisories. No source change.

## 0.1.3 — 2026-11-30

Patch: fixes and logging only, no change a host has to adapt to. The one signature change (`markRead()` returns an `int`) is additive for callers.

### Fixed

- A conversation whose other account has been deleted shows the label `DELETED_LABEL` ("Konto gelöscht") instead of an empty name (`Conversation::displayName()`).

### Changed

- `ConversationService::markRead()` returns how many messages it marked (return type `int`, was `void`). Callers that ignore the return value are unaffected.
- Realtime: a failed announce now writes a warning with the type, conversation ID, message ID and exception class. No message text or addresses are logged. `report()` still runs as before.

### Upgrading

- No migration, no new config key, Control-Panel bundle unchanged.

## 0.1.2 — 2026-11-16

### Changed

- `composer.json` requires `goldnead/statamic-teams` `^0.5` (was `^0.4`). Composer treats a 0.x minor as breaking, so `^0.4` did not accept teams 0.5.0 and a site could not install both. No code change: teams 0.5 only adds (more than one role per member, new events and a migration), messaging uses no part of it that changed.

### Upgrading

- Update `goldnead/statamic-teams` to 0.5 and run `php artisan migrate` for its new tables.

## 0.1.1 — 2026-10-15

### Fixed

- `composer.json` required `goldnead/statamic-teams` as a dev branch and set `minimum-stability` to `dev`, so 0.1.0 could not be installed from Packagist. It now requires `^0.4` and `stable`.

## 0.1.0 — 2026-10-15

### Security

- A member who has left the recipient team can no longer read or write the team's conversations; before, a participant row from their time in the team kept the access. The initiator is unaffected.

### Changed (breaking for direct database access)

- Message texts are stored encrypted (`encrypted` cast on `Message::$body`). The encryption depends on `APP_KEY`; a key change is only safe with `APP_PREVIOUS_KEYS`, otherwise the messages are lost. Two new migrations widen `messages.body` to `longText` and encrypt the existing plain rows (idempotent, in chunks, reversible). Raw `DB::table('messages')` reads now return ciphertext. Erasing an account clears the body through the model so the empty text is stored encrypted too.

### Added

- Realtime messaging over websockets (Laravel Reverb, or Pusher protocol), on as soon as `broadcasting.default` is a `reverb` or `pusher` connection and silently off otherwise. `MessageBroadcast` on private channels `messaging.conversation.{id}` and `messaging.user.{key}` for sent, hidden and restored messages, carrying two ids and no text or name; the browser fetches the message from `GET /messaging/realtime/{conversation}/messages/{message}`. Channel authorisation is registered by the addon (participants who may still read and have not blocked). New Antlers tag `{{ messaging:realtime }}`, prebuilt script served at `/messaging/realtime.js` (`resources/dist/realtime`), `ConversationService::present()`, `config/messaging.php`. See "Realtime in 3 steps" in the README.
- Control Panel: **Messages** listing and detail (metadata only, never texts or names of anonymous initiators), moderation (hide and unhide a message of a reported conversation with a reason, unblock a participant), a dashboard widget, and the permissions `view messaging` and `manage messaging`. New migration for `messages.hidden_reason` and `hidden_at`; `ConversationService::hideMessage()`, `unhideMessage()`, `unblock()`.

- `ConversationService::MAX_BODY_LENGTH` (10000 characters) and `MessagingException::bodyTooLong()`.
- `Conversation::initiatorKey()` and an optional `$initiatorKey` argument on `Conversation::displayName()`.
- `LICENSE.md`, `.gitattributes`, Larastan (level 5), a CI matrix over PHP, Laravel and `--prefer-lowest`, and a MySQL run through `phpunit.mysql.xml`.

### Changed

- Erasing the recipient's account clears `conversations.recipient_user_id`.
- `ConversationService::thread()` names each sender once and looks the initiator up once, instead of querying per message.
- The first write of a team member without a participant row uses `firstOrCreate`, so two simultaneous first writes no longer collide on the unique key.
- `extra.statamic` carries `slug` and the developer link.
