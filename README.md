# dianasms-esms (Laravel ESMS)

A tiny Laravel helper package that sends SMS through the ESMS gateway (`login.esms.com.bd`, sold as DianaHost bulk SMS). One static call, `Esms::send()`, handles one or many recipients, optional scheduling, and Bangladeshi phone number cleanup.

- **Made by:** asifulmamun ([GitHub](https://github.com/asifulmamun))
- **When:** written on 2025-08-10 and last changed on 2025-08-11 (11 commits, from git history)
- **Stack:** PHP 8.1+, `illuminate/http` 10 or 11 (Laravel HTTP client)

## How to open and run

1. Have a Laravel 10 or 11 app (PHP 8.1 or newer).
2. Install the package:
   ```bash
   composer require asifulmamun/dianasms-esms
   ```
   If the package is not on Packagist for you, add this repository as a VCS repository in your app's `composer.json` first.
3. Get an API token and sender ID from your ESMS / DianaHost bulk SMS account (https://www.dianahost.com/bulk-sms-service/).
4. Add these to your app's `.env`:
   ```
   ESMS_BASE_URL=https://login.esms.com.bd
   ESMS_API_TOKEN="XXXXXXXXXXXXXXXX"
   ESMS_SENDER_ID="XXXXXXXX"
   ESMS_TYPE=plain
   ESMS_TIMEOUT=10
   ESMS_HTTP_MODE=json
   ```
5. Optional: to override settings through Laravel config, copy `vendor/asifulmamun/dianasms-esms/config/esms.php` to your app's `config/esms.php`. The package has no service provider, so `php artisan vendor:publish` has nothing to publish. Without the copy, the package reads its own `config/esms.php`, which reads the `.env` values above.
6. Send a message:
   ```php
   use Asifulmamun\DianasmsEsms\Esms;

   $result = Esms::send('017XXXXXXXX', 'Your OTP: XXXX');
   ```
   Or without the `use` line:
   ```php
   \Asifulmamun\DianasmsEsms\Esms::send('017XXXXXXXX', 'Your OTP: XXXX');
   ```

### Several recipients and scheduling

```php
Esms::send(['017XXXXXXXX', '88018XXXXXXXX'], 'Hello');
Esms::send('017XXXXXXXX,018XXXXXXXX', 'Hello', ['schedule_time' => '2025-08-20 10:30']);
```

### Per-call overrides

Options passed to `send()` win over config and `.env`:

```php
Esms::send('017XXXXXXXX', 'Hello', [
    'base_url'  => 'https://login.esms.com.bd',
    'api_token' => 'xxxxxxxxxxx',
    'timeout'   => 20,
    'sender_id' => 'xxxxxxxxx',
    'http_mode' => 'json', // or 'form'
]);
```

`send()` always returns an array: the gateway's JSON on success, or `['status' => 'error', 'message' => '...']` on a missing token, no valid recipient, an HTTP error or a connection error.

## Project docs

- Agent rules: [AGENTS.md](AGENTS.md) (CLAUDE.md points there)
- Analysis, architecture, structure: [docs/](docs/)
- Task and log skill: [skills/task-log-manage/SKILL.md](skills/task-log-manage/SKILL.md)

## History

### Changelog — fixes applied

- 2026-12-19, commit `43a1ef7`: `Esms::send()` no longer throws a `TypeError` when the gateway answers with JSON that is not an object or list (for example a bare string). It now returns `[]` in that case, the same as it already did for an empty or non-JSON body.
- 2026-12-19: README fixed. The old install step ran `vendor:publish` with an `EsmsServiceProvider` that does not exist; it now explains how to copy the config by hand. Example phone numbers are now placeholders.

### Known issues / security notes

- **No real secrets found.** The API token is read from `.env`; only `XXXX` placeholders appear in the code and history.
- **Phone number in history:** earlier versions of this README used a real-looking Bangladeshi mobile number in the examples. It is replaced with a placeholder now, but it is still visible in old commits of this public repository. History was not rewritten.
- **Default sender ID:** `config/esms.php` and `src/Esms.php` fall back to the sender ID `8809601003650` when `ESMS_SENDER_ID` is not set. Messages from another account would go out with that ID (or be rejected). Set `ESMS_SENDER_ID` in every app. Not changed, to keep behaviour the same.
- **No service provider / auto-discovery:** config is not merged or publishable through Laravel; see step 5 above.
- **Laravel 12 not allowed** by the `illuminate/http` constraint (`^10.0|^11.0`).
- **Dead code in `formatPhone()`:** the `+`/`+880` branches can never match, because `+` and non-digits are stripped first. Results are still correct.
- **Loose number check:** any number with 8 or more digits is accepted as international, so a mistyped local number may be sent as-is.
- **No tests.**

## License

MIT, see [LICENSE](LICENSE).
