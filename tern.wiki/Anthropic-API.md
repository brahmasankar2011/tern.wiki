# Anthropic API compatibility (planned, v2.0)

Tern will accept requests in the Anthropic Messages API format, so existing clients can point at a local Tern server. Tern does not serve Claude models. This is a wire-protocol layer on top of Tern's own models.

## Planned endpoints
- `POST /v1/messages`

## Planned request fields
- `model` (required)
- `max_tokens` (required)
- `messages`
- `system` (top-level, not inside `messages`)
- `temperature`, `top_p`, `top_k`, `stop_sequences`
- `stream`

Headers: `x-api-key` and `anthropic-version`.

## Streaming
Server-sent events, using the Anthropic event types such as `message_start`, `content_block_start`, `content_block_delta`, `content_block_stop`, `message_delta`, and `message_stop`.

## Order of work
1. Non-streaming text responses.
2. Streaming.
3. Tool use, which is the largest piece and comes last.

## Before you implement
Check the current Anthropic API documentation for exact field names, event names, and error formats. This page may be out of date.
