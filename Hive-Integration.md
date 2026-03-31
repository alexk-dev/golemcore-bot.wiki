# Hive Integration

How `golemcore-bot` joins and operates under `golemcore-hive`.

> **See also:** [[Dashboard]], [[Configuration]], [[Webhooks]]

## Overview

Hive turns GolemCore Bot into a host that can join the broader GolemCore control plane.

The current bot-side integration covers:

- joining Hive with an enrollment token and server URL
- persisted machine authentication and reconnect state
- control-channel command delivery into the `hive` execution channel
- structured lifecycle signal emission
- dashboard status plus join, reconnect, and leave actions
- inspection-oriented control flows for active sessions

## Configuration layers

Hive behavior spans three layers:

1. `RuntimeConfig.HiveConfig`
   - editable runtime behavior visible in the dashboard
2. `bot.hive.*`
   - optional managed bootstrap overrides from application properties
3. dedicated Hive session state
   - machine auth and reconnect state stored separately from editable runtime config

Rules:

- `RuntimeConfig.HiveConfig` is the source of truth for editable behavior
- if `bot.hive.*` is present, the dashboard exposes Hive settings as property-managed
- secrets and rotating tokens are not stored in runtime config

## Join code format

Hive onboarding uses a single join code string:

- format: `<TOKEN>:<URL>`

Example:

- `et_abc123.secretvalue:https://hive.example.com`

The bot splits on the first `:`:

- left side: reusable enrollment token
- right side: Hive server URL

## Stored state

### Runtime fields

`hive.json` stores non-secret runtime fields such as:

- `enabled`
- `serverUrl`
- `displayName`
- `hostLabel`
- `autoConnect`
- `managedByProperties`

### Session state

Persistent machine auth is stored in `preferences/hive-session.json`.

That file contains bot-owned machine state such as:

- `golemId`
- `serverUrl`
- `controlChannelUrl`
- access and refresh JWTs
- token expiration timestamps
- reconnect and heartbeat metadata

Buffered control commands are persisted separately in `preferences/hive-control-inbox.json`.

## Dashboard actions

The dashboard Hive tab uses dedicated action endpoints:

- `GET /api/hive/status`
- `POST /api/hive/join`
- `POST /api/hive/reconnect`
- `POST /api/hive/leave`

`POST /api/hive/join` accepts a transient `joinCode` only for the action itself. The raw join token is not persisted into `hive.json`.

## Current scope

The current bot-side slice includes:

- manual or managed join code parsing
- machine registration against Hive
- persisted `HiveSessionState`
- reconnect via refresh-token rotation
- periodic heartbeat maintenance
- control channel connect and reconnect loop
- buffered control command inbox for diagnostics
- dispatch into the regular `hive` channel execution queue
- batch event publishing for acknowledgements, runtime events, progress updates, thread messages, and usage snapshots
- explicit `hive_lifecycle_signal` tool for Hive card-bound turns
- automatic lifecycle signals for deterministic runtime outcomes

## Control command event types

Hive may send these control-channel envelope event types:

- `command`
  - regular card-bound prompt execution and requires `body`
- `command.stop`
  - request stop for the active Hive thread run
- `command.cancel`
  - alias of `command.stop` for control-plane initiated cancellation

`command.stop` and `command.cancel` do not enqueue a new inbound user message. They route directly to the existing session stop path for the `hive` channel.

## Lifecycle signal emission

The bot emits card lifecycle signals in two ways:

1. automatically from deterministic runtime outcomes
   - `TURN_STARTED -> WORK_STARTED`
   - `TURN_FAILED -> WORK_FAILED`
   - `TURN_FINISHED(reason=user_interrupt) -> WORK_CANCELLED`
2. explicitly from the Hive-only `hive_lifecycle_signal` tool
   - `PROGRESS_REPORTED`
   - `BLOCKER_RAISED`
   - `BLOCKER_CLEARED`
   - `REVIEW_REQUESTED`
   - `WORK_COMPLETED`
   - `WORK_FAILED`

This keeps Hive board state driven by structured runtime events instead of assistant prose.
