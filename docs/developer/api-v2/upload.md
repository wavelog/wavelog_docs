# Upload

The Upload resource sends the QSOs that are still waiting for Club Log, HRDLog.net
or eQSL **now**, instead of waiting for the next scheduled (cron) upload. It is
meant for loggers that offer an "upload now" button, or that upload after logging.

- **Base path:** `/api/v2/upload`
- **Scope:** `upload:write`
- **Since version:** <span class="wl-since">3.2.6</span>

The uploads work exactly like the manual upload pages in Wavelog and the cron jobs:
the same QSOs are picked, the same rules apply, and QSOs are marked as sent the same
way. Only the stations of the token owner are touched.

!!! note
    Read the [API v2 overview](index.md) first for authentication, the response
    envelope and error codes.

## Services

| Service | Name in the API | Set up per | Set up when |
| --- | --- | --- | --- |
| Club Log | `clublog` | station location | Club Log email and password in the account, and Club Log upload not disabled at the station |
| HRDLog.net | `hrdlog` | station location | HRDLog username and upload code at the station, and HRDLog upload not disabled |
| eQSL | `eqsl` | account | eQSL username and password in the account (QSOs of station locations with an eQSL QTH nickname) |

Club Log and HRDLog upload every station location of the token owner where they
are set up. eQSL always covers the whole account, as everywhere in Wavelog.

LoTW, QRZ.com and QO-100 Dx Club are not available through this resource.

## Limits set by the admin

Two settings in `application/config/config.php` apply:

- `disable_manual_clublog`, `disable_manual_hrdlog`, `disable_manual_eqsl`: the
  same switches that turn off manual syncing in the web UI. A disabled service
  answers `"status": "disabled"` and uploads nothing.
- `api_upload_cooldown` (minutes, default `15`, `0` turns it off): after an upload
  to a service, the same user can upload to that service again only after this
  time. Until then the service answers `"status": "cooldown"` and uploads nothing.
  The cooldown starts only when QSOs were actually sent, so a call with nothing
  pending does not start it.

A logger may therefore call the resource after every QSO: the first call uploads,
the QSOs logged during the cooldown wait, and the first call after it uploads them
in one batch.

## Endpoints

| Verb | Path | Scope | Purpose | Since version |
| --- | --- | --- | --- | --- |
| `POST` | `/api/v2/upload` | `upload:write` | Upload the pending QSOs now | <span class="wl-since">3.2.6</span> |

## Upload now

`POST /api/v2/upload`

Uploads the pending QSOs right away and reports the result per service and station
location.

**Body fields (optional):**

| Field | Notes |
| --- | --- |
| `services` | Array of service names (`clublog`, `hrdlog`, `eqsl`); default: all |

```bash
curl -X POST https://<WAVELOG_URL>/index.php/api/v2/upload \
     -H "Authorization: Bearer wl2_your_token_here" \
     -H "Content-Type: application/json" \
     -d '{ "services": ["clublog", "hrdlog", "eqsl"] }'
```

```json
{
  "data": {
    "results": [
      {
        "service": "clublog",
        "station_profile_id": 1,
        "status": "ok",
        "pending_before": 12,
        "pending_after": 0,
        "errors": []
      },
      {
        "service": "hrdlog",
        "station_profile_id": 1,
        "status": "error",
        "pending_before": 3,
        "pending_after": 0,
        "errors": ["Invalid tokenInvalid HRDLog-Code, stopped at Call: W1AW Band: 20m Mode: CW Time: 2026-06-16 17:12:00"]
      },
      { "service": "eqsl", "status": "cooldown", "pending": 4, "retry_after": 540 }
    ]
  }
}
```

One entry per station location the service is set up for; eQSL has
`"scope": "account"` instead of `station_profile_id`. A service that is not
uploaded has a single entry with `status`:

| `status` | Meaning |
| --- | --- |
| `disabled` | Turned off by the admin (`disable_manual_<service>`) |
| `not_configured` | Set up nowhere for the token owner |
| `cooldown` | Uploaded recently; `pending` QSOs wait, try again after `retry_after` seconds |

An uploaded service reports:

| Field | Meaning |
| --- | --- |
| `status` | `ok`, or `error` when the upload reported errors |
| `pending_before` / `pending_after` | QSOs waiting for upload before and after the call |
| `errors` | Error messages reported by the upload (at most 20). Club Log and eQSL report no per-QSO errors: if QSOs are left in the queue, this holds Club Log's reply or, for eQSL, a pointer to the Wavelog log |

As in the upload pages, a QSO a service rejects for good is marked and not tried
again, and an invalid HRDLog upload code turns HRDLog off at the station, which
empties its queue. A QSO still in the queue (`pending_after`) is tried again with
the next upload.

!!! note "Duration"
    The request returns once all uploads are done. A large backlog can take a long
    time, and Club Log waits 11 seconds after each station location to stay within
    its rate limit. QSOs are marked as they are uploaded, so if a request is cut off,
    just call it again. Use a long client timeout. Wavelog recommends a PHP
    `max_execution_time` of at least 600 seconds.

**Errors:**

| Status | Code | When |
| --- | --- | --- |
| 400 | `validation_error` | `services` is not an array or names an unknown service (`details.allowed` lists the valid names) |
| 403 | `insufficient_scope` | The token lacks `upload:write` |

## Clubstations

The upload pages of a clubstation are officer-only, and so is this resource: a
member token below level 9 gets `403 insufficient_club_permission`, and the
`upload:write` scope is not offered to such members when they create a token. See
[Clubstation tokens](clubstation.md).
