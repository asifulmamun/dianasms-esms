# Analysis

Analysis done on 2026-12-19.

## What it is

A Composer library (`asifulmamun/dianasms-esms`, MIT) for Laravel apps. It wraps the ESMS v3 send endpoint (`POST {base_url}/api/v3/sms/send`, Bearer token) in one static method, `Esms::send()`.

## Origin

All 11 commits are by asifulmamun, on 2025-08-10 and 2025-08-11. The package started as a basic sender, then gained a JSON/form `http_mode` switch and per-call option overrides.

## Behaviour

- Settings order: per-call `$options` > app `config('esms.*')` > package `config/esms.php` (reads `.env`) > hardcoded default.
- Missing token → `['status' => 'error', 'message' => 'Missing ESMS_API_TOKEN']`, no request sent.
- Recipients: string (comma separated) or array; Bangla digits converted, non-digits stripped, `01XXXXXXXXX` → `8801XXXXXXXXX`, duplicates removed, numbers under 8 digits dropped.
- Optional `schedule_time` (`Y-m-d H:i`) passed through.
- HTTP and connection errors are caught and returned as an error array.

## Findings

- No real secret in current files or history; only placeholders.
- Bug fixed: a non-array JSON body caused a `TypeError` (return type `array`).
- README referenced a non-existent `EsmsServiceProvider` (fixed in docs).
- Example phone number in README replaced with a placeholder (old one remains in history).
- Open items are listed in the README under "Known issues / security notes".
