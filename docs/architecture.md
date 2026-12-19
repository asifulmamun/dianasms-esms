# Architecture

```
Laravel app code
   │  Esms::send($to, $msg, $options)
   ▼
src/Esms.php
   ├─ option()  → $options, else cfg()
   ├─ cfg()     → config('esms.*'), else package config/esms.php (env())
   ├─ normalizeRecipients() → formatPhone() per number, de-duplicate, join with ","
   └─ Http::timeout()->acceptJson()->withToken()  (JSON or form body)
         │ POST {base_url}/api/v3/sms/send
         ▼
      ESMS gateway → JSON reply → returned as array
```

- Stateless: one static class, no service provider, no facade of its own, no database.
- Depends on Laravel's `Http` facade, so it must run inside a booted Laravel app.
- Errors never throw to the caller for HTTP or connection failures; they come back as `['status' => 'error', ...]`.
