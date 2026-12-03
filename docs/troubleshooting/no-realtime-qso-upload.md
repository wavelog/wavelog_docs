# No Realtime QSO Upload When Logging via API

Realtime upload happens when you log a QSO in the logging interface of Wavelog itself.

QSOs sent by third-party programs through the API are uploaded in realtime only in one case: <span class="wl-since">3.2.6</span> a single QSO created through [API v2](../developer/api-v2/qso.md#realtime-upload) with `"realtime": true`, which the program has to send. Everything else — the older API (`/api/qso`, used for example by WavelogGate), bulk creates and ADIF imports — is not uploaded in realtime; those QSOs go out with the next scheduled (cron) upload, so make sure the upload jobs are enabled in the Cron Manager.
