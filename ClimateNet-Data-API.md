# ClimateNet Data API (`climate_net_api`)

The Lambda behind the public developer API. Serves two routes through one API
Gateway **HTTP API**: climate readings from RDS, and the device list that tells
callers which `device_id` values exist.

```text
GET /getData?device_id=8&…          GET /getDevices
   │                                   │
   ▼                                   ▼
API Gateway (HTTP API, payload format 2.0)
   │                                   │
   ▼                                   ▼
climate_net_api Lambda ──────────────────┐
   │                                     │
   ▼                                     ▼
RDS PostgreSQL                    Django backend
device8, device12, …              climatenet.am/api/list/
   │                                     │
   ▼                                     ▼
JSON (gzipped when large)         JSON (field-allowlisted)
```

> [!NOTE]
> The two routes have **no shared dependency**. `/getData` never calls Django,
> and `/getDevices` never opens a database connection, so an outage on one side
> does not affect the other.

## Quick Start

List devices, fetch readings, optionally by date range. Wide ranges may return
gzipped — add `--compressed`.

```bash
curl "https://emvnh9buoh.execute-api.us-east-1.amazonaws.com/getDevices"
curl "https://emvnh9buoh.execute-api.us-east-1.amazonaws.com/getData?device_id=8"
curl --compressed "https://emvnh9buoh.execute-api.us-east-1.amazonaws.com/getData?device_id=8&start_time=2025-01-01&end_time=2025-01-31"
```

---

## Setup

First-time setup is steps 1–6. Shipping new code is **1 → 3**.

### 1. Build the zip

```bash
cd climate_net_api
chmod +x install.sh && ./install.sh
```

For an arm64 function:

```bash
PLATFORM=manylinux2014_aarch64 ./install.sh
```

The script prints the packaged extension. It must end in `-linux-gnu.so` and
match the function's architecture.

> [!WARNING]
> `psycopg2-binary` ships a compiled C extension, so the wheel must match the
> Lambda runtime rather than the build machine. A plain `pip install` produces a
> macOS binary and the function fails at import with
> `No module named 'psycopg2._psycopg'`. Always build with `install.sh`.

### 2. Configure the function

| Setting      | Value                          |
| ------------ | ------------------------------ |
| Runtime      | `python3.13`                   |
| Architecture | must match the zip from step 1 |
| Memory       | 1024 MB                        |
| Timeout      | 30 s                           |

At 128 MB a large query is OOM-killed and API Gateway returns a 502 with no
CORS headers, which reads as a CORS bug.

### 3. Upload the zip

**Code → Upload from ▾ → .zip file**. Handler stays
`lambda_function.lambda_handler`.

> [!IMPORTANT]
> Uploaded code goes live immediately — there is no staging step. To test first,
> create a second function with the same role, VPC and variables, and attach it
> to a temporary route.

### 4. Set environment variables

| Variable            | Required          | Default                           |
| ------------------- | ----------------- | --------------------------------- |
| `DB_HOST`           | for `/getData`    | —                                 |
| `DB_USER`           | for `/getData`    | —                                 |
| `DB_PASSWORD`       | for `/getData`    | —                                 |
| `DB_NAME`           | for `/getData`    | —                                 |
| `DB_SSLMODE`        | no                | `require`                         |
| `BOT_SHARED_SECRET` | for `/getDevices` | —                                 |
| `DEVICES_URL`       | no                | `https://climatenet.am/api/list/` |

This Lambda uses **environment variables, not `config.py`**, so credentials are
never bundled into the deployment package. A missing variable produces a 500
naming it in CloudWatch.

> [!NOTE]
> `DB_SSLMODE` defaults to `require` on purpose. libpq's own default is
> `prefer`, which silently falls back to an unencrypted connection if the TLS
> handshake fails.

> [!IMPORTANT]
> `BOT_SHARED_SECRET` must match `BOT_SHARED_SECRET` in the Django backend's
> environment. Django gates the device list on a `Referer`/`Origin` allowlist or
> on this secret; a Lambda sends neither header, so the secret is the only way
> through. If they differ, `/getDevices` returns 502.

### 5. Connect API Gateway

**Develop → Routes → Create**: method `GET`, path `/getData`, then
**Attach integration → Lambda function**, payload format **2.0**.

Repeat for `/getDevices`, attaching the **same** integration — one function
serves both routes, so no second Lambda or invoke permission is needed.

See [Creating AWS API Gateway](https://github.com/ClimateNetTumoLabs/lambda-functions/wiki/Creating-AWS-API-Gateway).

### 6. Add test events

**Test → Create new event**, payload format 2.0:

```json
{
    "version": "2.0",
    "routeKey": "GET /getData",
    "rawPath": "/getData",
    "rawQueryString": "device_id=8&start_time=2023-01-01&end_time=2026-07-22",
    "headers": { "accept": "*/*" },
    "queryStringParameters": {
        "device_id": "8",
        "start_time": "2023-01-01",
        "end_time": "2026-07-22"
    },
    "requestContext": {
        "apiId": "<api-id>",
        "http": {
            "method": "GET",
            "path": "/getData",
            "protocol": "HTTP/1.1",
            "sourceIp": "1.1.1.1",
            "userAgent": "curl/8.4.0"
        },
        "routeKey": "GET /getData",
        "stage": "$default"
    },
    "isBase64Encoded": false
}
```

Vary `queryStringParameters` for the `/getData` cases — the handler reads
nothing else from the event on that route:

| Event            | `queryStringParameters`          | Expected                     |
| ---------------- | -------------------------------- | ---------------------------- |
| `default-window` | `{"device_id":"8"}`              | 200, ~1 day of rows          |
| `narrow-range`   | `device_id` + a one-day range    | 200, plain JSON              |
| `wide-range`     | `device_id` + a multi-year range | 200, `isBase64Encoded: true` |
| `bad-input`      | `{"device_id":"abc"}`            | 400 with CORS headers        |

For `/getDevices`, change `rawPath` to `/getDevices` and set
`queryStringParameters` to `null` — that route dispatches on the path and takes
no parameters.

On `wide-range` the console shows base64 gibberish — that is the gzip working,
not a failure. Check `Duration` < 30,000 ms and `Max memory used` < 1024 MB.

Then verify over HTTP, where browsers decompress automatically:

```text
https://<api-id>.execute-api.us-east-1.amazonaws.com/getData?device_id=8&start_time=2023-01-01&end_time=2026-07-22
```

---

## API Contract: `GET /getDevices`

The public device list — which `device_id` values `/getData` accepts. Takes no
parameters.

```json
[
    {
        "id": 1,
        "generated_id": 8,
        "location": "V. Sargsyan",
        "location_en": "V. Sargsyan",
        "location_hy": "Վ․ Սարգսյան",
        "region": "Yerevan",
        "region_en": "Yerevan",
        "region_hy": "Երևան",
        "country": "Armenia",
        "country_en": "Armenia",
        "country_hy": "Հայաստան",
        "latitude": "40.185285",
        "longitude": "44.560020",
        "LTR390": "valid",
        "BME280": "valid",
        "PMS5003": "valid",
        "Wind": "valid",
        "Rainfall": "valid",
        "Status": "online",
        "last_updated": "2026-07-27T12:54:17.510741+04:00",
        "created_at": "2023-11-16T16:32:00+04:00",
        "issues": []
    }
]
```

Pass `generated_id` to `/getData` as `device_id`.

### Where this data comes from

Not from RDS. There is **no device registry in the database** — the only thing
RDS holds is one readings table per device. The metadata above lives in the
Django backend's own database, and the Lambda fetches it from
`DEVICES_URL` (default `https://climatenet.am/api/list/`) with the
`X-Bot-Secret` header.

The backend already restricts anonymous callers to devices with public
visibility, and excludes devices with no data, so the Lambda applies no filter
of its own beyond the field allowlist.

Responses are UTF-8 with `Content-Type: application/json; charset=utf-8`, so the
Armenian `_hy` fields arrive readable rather than as `\uXXXX` escapes. Both
forms are valid JSON and parse identically, but the escaped form is unreadable
in curl and roughly twice the bytes.

> [!WARNING]
> `DEVICE_FIELDS` in `lambda_function.py` is an **allowlist, not a blocklist**.
> The Django response also carries `owner`, `owner_email`, `owner_is_admin`,
> `visibility` and `request_origin` — none of which belong on a public endpoint.
> Keeping it an allowlist means a field added to the Django model is not
> published here automatically. Do not replace it with a passthrough.
>
> This is also why the route cannot be an API Gateway `HTTP_PROXY` integration:
> HTTP APIs cannot transform response bodies, so a proxy would republish those
> fields verbatim.

| Code | Meaning                                          |
| ---- | ------------------------------------------------ |
| 200  | Success                                          |
| 502  | Django backend unreachable, or the shared secret does not match |
| 500  | `BOT_SHARED_SECRET` unset; details in CloudWatch |

---

## API Contract: `GET /getData`

| Parameter    | Required          | Format                                   |
| ------------ | ----------------- | ---------------------------------------- |
| `device_id`  | yes               | integer; selects the `deviceN` table     |
| `start_time` | with `end_time`   | `YYYY-MM-DD`                             |
| `end_time`   | with `start_time` | `YYYY-MM-DD`, inclusive of the whole day |

Omitting both times returns the 24 hours before the **newest reading in that
device's table** — anchored to the data, so an offline device returns its last
active day instead of nothing.

```json
{
    "keys": ["id", "timestamp", "uv", "lux", "temperature", "pressure", "humidity", "pm1", "pm2_5", "pm10", "wind speed", "rain", "wind direction"],
    "data": [[86245, "2026-07-21 17:30:00", 5, 52428, 33.01, 866, 31, 4, 4, 4, 1.47, 0, "NE"]]
}
```

`keys[i]` labels `data[…][i]`. Rows ascend by timestamp.

| Code | Meaning                                                    |
| ---- | ---------------------------------------------------------- |
| 200  | Success, possibly gzipped                                  |
| 400  | Bad parameters                                             |
| 413  | Range too large — see below                                |
| 500  | Server error; details in CloudWatch, never in the response |

All responses carry `Access-Control-Allow-Origin: *`.

---

## Compression and `--compressed`

A Lambda response is hard-capped at **6,291,556 bytes**. Wide date ranges used
to exceed it and fail with a 502.

Two mechanisms keep responses under the cap: values are rounded and timestamps
formatted in SQL, and bodies above 5 MB are gzipped and base64-encoded with
`Content-Encoding: gzip`. Together they roughly double what fits in one
response.

> [!IMPORTANT]
> Compression triggers on **response size, not `Accept-Encoding`**. curl does
> not send that header by default, so negotiating on it would leave the most
> common curl request uncompressed and over the cap.

| Client              | Behaviour                                                 |
| ------------------- | --------------------------------------------------------- |
| Browser, `fetch()`  | Decompresses automatically. **No frontend change needed** |
| Python `requests`   | Decompresses automatically                                |
| `curl --compressed` | Decompresses                                              |
| `curl` (bare)       | Prints raw gzip **binary** to the terminal                |

```bash
curl -s --compressed "https://<api-id>.execute-api.us-east-1.amazonaws.com/getData?device_id=8&start_time=2023-01-01&end_time=2026-07-22"
```

Without `--compressed` curl still receives the full response, it just does not
decode it. Piping through `gunzip` works too.

---

## Limit: When a Range Is Too Large

Even gzipped, a response has a ceiling. It is not a fixed row count — it depends
on how well the readings compress. Measured on a full response envelope:

| Data                         | Max rows in one response | ≈ years at 15-min readings |
| ---------------------------- | -----------------------: | -------------------------: |
| Clean 2-decimal values       |                  172,435 |                       4.92 |
| Noisy, high-precision values |                  119,264 |                       3.40 |

**Nothing is silently truncated.** Past the ceiling the request is refused with
`413` and no partial data:

```json
{ "error": "Response too large even compressed. Request a narrower date range." }
```

A separate `413` fires first if the range holds more than 300,000 readings,
which stops the function running out of memory before it fetches anything:

```json
{ "error": "Range holds more than 300000 readings. Request a narrower date range." }
```

### Working Around It

Split the request into date chunks and concatenate `data` client-side. `keys` is
identical in every response and rows ascend by timestamp, so chunks joined in
date order need no re-sorting.

Aim for **≤100,000 rows per request**:

| Reading interval | Rows per year | Safe chunk |
| ---------------- | ------------: | ---------- |
| 1 min            |       525,600 | ~2 months  |
| 5 min            |       105,120 | ~11 months |
| 10 min           |        52,560 | ~1.5 years |
| 15 min           |        35,040 | ~2.5 years |
| 30 min           |        17,520 | ~5 years   |
| 60 min           |         8,760 | ~10 years  |

```bash
for year in 2021 2022 2023 2024 2025 2026; do
  curl -s --compressed "$INVOKE_URL/getData?device_id=8&start_time=$year-01-01&end_time=$year-12-31" \
    -o "device8_$year.json"
done
```

If a single device ever needs more than this in one call, the fix is streaming
the response from S3 rather than returning it inline — a design change, not a
tuning knob.

---

## Local Testing

`local_test.py` runs the handler against a local PostgreSQL seeded with the same
schema `data_to_rds` creates. No AWS resources, no production credentials.

```bash
createdb climatenet_test
python3 -m venv venv && ./venv/bin/pip install -r requirements.txt
./venv/bin/python local_test.py
```

12 tests cover the payload cap, gzip round-trip, row ordering, the default
window, empty tables, input validation and malformed events.

---

## Rollback

Snapshot first with **Actions ▾ → Publish new version** — this freezes code
_and_ configuration, including the runtime.

Restore **code and runtime together**: the zip's `psycopg2` binary is compiled
for one Python minor version, so reverting the runtime alone gives
`No module named 'psycopg2._psycopg'`.

> [!WARNING]
> Reverting to `python3.9` is possible only until **March 3, 2027**, when AWS
> blocks updating functions to that runtime.

---

## Troubleshooting

| Symptom                               | Fix                                                                |
| ------------------------------------- | ------------------------------------------------------------------ |
| `No module named 'psycopg2._psycopg'` | Rebuild with `install.sh`, matching `PLATFORM` to the architecture |
| Every request times out at 30 s       | Match VPC, subnets and security groups to RDS                      |
| `Missing environment variable(s): …`  | Set all four `DB_*` variables                                      |
| 502, browser reports a CORS error     | Raise memory to 1024 MB; real error is in CloudWatch               |
| Console shows base64 gibberish        | Expected — the response was gzipped                                |
| curl prints binary                    | Add `--compressed`                                                 |
| `/getDevices` returns 502             | Backend down, or `BOT_SHARED_SECRET` does not match Django's       |
| `/getDevices` returns 500             | `BOT_SHARED_SECRET` not set on the function                        |
| `/getDevices` returns readings        | Path mismatch — the handler matches the last segment, `getDevices` |

**Known limitation:** CORS headers are attached to every response the function
returns, but not to ones API Gateway generates itself (502, 504, 429). Those
reach the browser without CORS headers. Only configuring CORS on the HTTP API
fixes it — and that makes API Gateway override the function's headers.

---

## Related Pages

- [Creating AWS Lambda Function](https://github.com/ClimateNetTumoLabs/lambda-functions/wiki/Creating-AWS-Lambda-function)
- [Creating AWS API Gateway](https://github.com/ClimateNetTumoLabs/lambda-functions/wiki/Creating-AWS-API-Gateway)
