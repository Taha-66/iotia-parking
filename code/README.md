# IoTIA parking application

This implements the architecture in section 9 of the local plate research: Next.js dashboard, Supabase, a local MQTT bridge and the existing local recognition models. The UI is French. The existing model archives remain unchanged.

## Current status

- Dashboard implemented: latest plate, confidence, explicit event provenance, history/search, allowlist, operator login, connection state and barrier commands.
- Local Node MQTT worker implemented: validates messages, checks the allowlist, persists events, publishes commands, consumes device acknowledgements and expires stale commands.
- Device runner implemented: image/webcam inference using the recovered detector and CRNN, clearly labeled saved-result replay, and a simulated barrier receiver. Hardware actuation is not implemented.
- Existing best weights and the matching reader source have been recovered into models/ and device/vendor/. See device/recovery_manifest.json for archive/member/checksum details. Those large files are ignored by Git.
- No broker account has been created. No active Supabase project has been assigned. No schema has been applied remotely. No live end-to-end or fresh AI inference is claimed until the required environment is configured and tested.

## Architecture and the tunnel

```text
Camera/image -> local detector + reader -> online MQTT broker
                                            |
                                      local Node worker
                                            |
                                         Supabase <-> Next.js dashboard
                                            |
                            queued command -> worker -> MQTT -> device simulator
                                            ^                     |
                                            +------- ACK ----------+
```

The online broker accepts outbound MQTT/TLS connections from the device and worker. It does not need a tunnel. The browser reads Supabase and queues commands there, so a hosted dashboard does not need an inbound connection to the PC either.

A Cloudflare tunnel is useful only if you want to share the locally served dashboard or add a local camera/API endpoint. The PC, worker and device must stay running for recognition and actuation. A permanent hosted dashboard can remain accessible while the PC is off, but its device status becomes offline.

## 1. Preview the dashboard

In PowerShell, from this directory:

```powershell
npm.cmd install
npm.cmd run dev
```

Open http://127.0.0.1:3000. Without credentials, the application shows its real unconfigured state. It does not create fake detections. The production build is a static Next.js export in out/:

```powershell
npm.cmd test
npm.cmd run build
python -m http.server 3000 --bind 127.0.0.1 --directory out
```

## 2. Create the online broker

Proposed provider: EMQX Cloud Serverless. It supports MQTT/TLS and has a free usage quota. Review the current quota and spending settings in your account before provisioning. No paid resource has been created by this task.

1. Create/sign into your account at https://www.emqx.com/en/cloud/serverless-mqtt.
2. Create a Serverless deployment and record its hostname and TLS port, normally 8883.
3. Create worker/device credentials and topic permissions. Keep passwords local.
4. The worker subscribes to detections, status and acks, and publishes commands. The device does the reverse. Scope both accounts to iotia/pc-01/ only.
5. Verify the connection using MQTTX or the supplied clients. Do not use a public anonymous broker for real plate data or barrier commands.

Topic contract:

| Topic | Publisher | Subscriber | Data |
| --- | --- | --- | --- |
| iotia/pc-01/detections | Device | Worker | event_id, device_id, plaque, confiance, heure, source |
| iotia/pc-01/commands | Worker | Device | id, device_id, OPEN_BARRIER command, expires_at |
| iotia/pc-01/acks | Device | Worker | matching command id, executed status, timestamp |
| iotia/pc-01/status | Device | Worker | state, mode, heartbeat timestamp |

Use QoS 1 and non-retained messages. Event UUIDs deduplicate repeated delivery. Commands expire after 90 seconds. The receiver records executed command IDs locally to avoid reopening on duplicates. No automatic opening is triggered by an OCR result; opening is an explicit operator action.

## 3. Configure a dedicated Supabase project

Do not reuse an unrelated project accidentally. The connected account's inactive project was not modified.

1. Select/create the intended active project in Supabase.
2. Review and run supabase/schema.sql once in its SQL editor. The SQL creates five iot_-prefixed tables with RLS. It does not drop existing tables.
3. Create the operator through Supabase Authentication. Add their exact Auth UUID to iot_operators using the commented SQL at the bottom of schema.sql. Signing up alone grants no parking access.
4. Copy .env.example to .env.local. Set the project URL and browser-safe publishable key.
5. Copy .env.worker.example to .env.worker. Set the same project URL, server secret/service-role key and broker credentials. Never put the server secret in a NEXT_PUBLIC_ variable.
6. Restart/rebuild the dashboard after changing its public environment values. Keep both environment files out of source control.

Operator access is shared across this single parking site. Only approved operators can read detections, maintain the allowlist or queue commands. Only the trusted local worker writes model events and command acknowledgements.

## 4. Start the worker and device

Use two terminals from the project folder:

```powershell
npm.cmd run worker
```

For the device, first install the lightweight MQTT dependency into an isolated environment:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r device/requirements.txt
.\.venv\Scripts\python.exe device/main.py --simulate-receiver
```

For distinct device credentials, add MQTT_DEVICE_USERNAME and MQTT_DEVICE_PASSWORD to .env.worker. Without them, the runner uses the standard MQTT credentials. Configure distinct broker accounts/ACLs before the actual demo.

After verifying worker/device status, log into the dashboard and test Open barrier. A queued/published command is not displayed as acknowledged until its matching device ACK arrives. The simulator opens for five seconds and then reports closed. It never drives a real motor.

## 5. Replay first, then test actual inference

To verify transport with an existing saved result, stop the receiver and run:

```powershell
.\.venv\Scripts\python.exe device/main.py --replay ../output/recognition/sanity-test/khazri_test_65.json
```

This sends a new timestamp/event ID but labels the source replay. It does not claim a new inference. Record replay evidence as transport testing only.

Actual inference additionally needs compatible CPU packages for torch, torchvision, ultralytics, pillow and opencv-python. Install them in a compatible Python environment using their official installation instructions, then record resolved versions. The task's lightweight environment does not install these large dependencies automatically. The recovered source and checkpoints are already present locally.

```powershell
.\.venv\Scripts\python.exe device/main.py --image C:/path/to/vehicle.jpg
.\.venv\Scripts\python.exe device/main.py --camera 0
```

The first implementation handles civilian plates with a series:number key. Special plate categories remain unreadable for allowlist purposes. Model confidence is not measured accuracy. Fresh inference/model compatibility must be verified before using screenshots as AI validation evidence.

## 6. Optional tunnel for a local demo

After login and RLS are configured, serve the production export and run:

```powershell
cloudflared tunnel --url http://127.0.0.1:3000
```

Cloudflare Quick Tunnels provide a temporary URL without a Cloudflare account/domain. The URL works only while the local web server and tunnel run. For permanent hosting, deploy the out/ static export instead; the MQTT worker still stays on the inference PC. No tunnel has been started or cloudflared installed by this task.

## Verification and remaining work

Protocol tests cover stale/invalid events, source labeling, plate normalization, UUIDs and command lifetime. Run npm test and npm run build. After configuration, capture real evidence of (1) fresh AI inference, (2) broker receipt, (3) stored dashboard event, and (4) command and matching ACK. Also test an unknown plate, an unreadable plate, a broker outage and duplicate delivery. Do not use unit tests or replay as model accuracy evidence.

The overdue report still requires commented source and actual AI/MQTT screenshots. Its filename must contain the student surname and first name. The December defense is a separate milestone.

Official setup references checked on 10 November 2026:

- https://docs.emqx.com/en/cloud/latest/create/serverless.html
- https://docs.emqx.com/en/cloud/latest/deployments/port_guide_serverless.html
- https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/
- https://supabase.com/docs/guides/database/postgres/row-level-security
- https://supabase.com/docs/reference/javascript/auth-signinwithpassword
