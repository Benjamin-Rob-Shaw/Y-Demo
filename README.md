# Y (Flock)

A social app built with Laravel 13, Svelte 5, Inertia and TypeScript.

## Features

- Posts with replies, reposts and likes
- Follow and mute users, plus search
- Direct messages with typing indicators and reactions
- Real-time updates over WebSockets (Laravel Reverb and Echo)
- In-app notifications
- AI chat page powered by Google Gemini
- Filament admin panel

## Run it locally

Requires PHP 8.4+, Composer and Node 22.

```bash
composer setup
composer run dev
```

Then set these in `.env`:

- `GEMINI_API_KEY` for the AI chat page
- `BROADCAST_CONNECTION=reverb` and the `REVERB_*` / `VITE_REVERB_*` values for real-time features

## Tests

```bash
./vendor/bin/pest
```
