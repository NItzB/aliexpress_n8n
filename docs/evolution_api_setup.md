# Evolution API – WhatsApp Connection Guide

This document explains how to connect (or re-connect) your personal WhatsApp
to the Evolution API instance used by the n8n automation.

## Prerequisites

- Docker Desktop running on your Mac
- The `aliexpress_n8n` project with `docker-compose.yml`

## 1. Start the Containers

```bash
cd /Users/nitzanbiron/Documents/repos/aliexpress_n8n
docker compose up -d
```

Wait ~20 seconds for the Evolution API to finish its database migrations.

## 2. Verify the API Is Running

```bash
curl -s http://localhost:8080/ | python3 -m json.tool
```

You should see `"status": 200` and the version number.

## 3. Delete Any Old Instance (If Re-Connecting)

If an instance named `AffiliateBot` already exists from a previous session:

```bash
curl -X DELETE 'http://localhost:8080/instance/delete/AffiliateBot' \
  -H 'apikey: my_secure_whatsapp_api_key_123'
```

## 4. Create a New WhatsApp Instance

```bash
curl -X POST 'http://localhost:8080/instance/create' \
  -H 'Content-Type: application/json' \
  -H 'apikey: my_secure_whatsapp_api_key_123' \
  -d '{
    "instanceName": "AffiliateBot",
    "token": "my_secure_whatsapp_api_key_123",
    "qrcode": true,
    "integration": "WHATSAPP-BAILEYS"
  }'
```

## 5. Scan the QR Code

### Option A – Via the Web Manager (Recommended)

1. Open **http://localhost:8080/manager** in your browser.
2. Enter API key: `my_secure_whatsapp_api_key_123`
3. Click on the **AffiliateBot** instance.
4. Click **"Get QR Code"**.
5. On your phone: WhatsApp → Settings → Linked Devices → Link a Device.
6. Scan the QR code on screen.

### Option B – Via the Terminal

```bash
curl -s -X GET 'http://localhost:8080/instance/connect/AffiliateBot' \
  -H 'apikey: my_secure_whatsapp_api_key_123'
```

Copy the `base64` string from the response, paste it into your browser's
URL bar, and scan the resulting QR code image.

> ⚠️ The QR code expires in ~20 seconds. Have your phone ready before
> requesting it. If it expires, just request again.

## 6. Verify the Connection

```bash
curl -s -X GET 'http://localhost:8080/instance/connectionState/AffiliateBot' \
  -H 'apikey: my_secure_whatsapp_api_key_123'
```

You should see: `{"instance":{"instanceName":"AffiliateBot","state":"open"}}`

## 7. List Your WhatsApp Groups

To find a group ID for the n8n workflow:

```bash
curl -s -X GET \
  'http://localhost:8080/group/fetchAllGroups/AffiliateBot?getParticipants=false' \
  -H 'apikey: my_secure_whatsapp_api_key_123' \
  | python3 -c "
import sys, json
groups = json.load(sys.stdin)
for g in groups:
    print(f'{g[\"id\"]}  -  {g.get(\"subject\", \"No Name\")}')
"
```

Copy the group ID (e.g., `120363...@g.us`) and paste it into the
`Send to WhatsApp` node in n8n, or into the workflow JSON.

---

## Troubleshooting

### QR Code Returns `{"count": 0}`

The most common cause is an outdated `CONFIG_SESSION_PHONE_VERSION` in
`docker-compose.yml`. Update it to the latest WhatsApp Web version.

The current working value is: `2.3000.1029241508`

To find the latest value, check:
https://github.com/EvolutionAPI/evolution-api/issues

### Connection Drops After a While

WhatsApp linked devices expire after ~14 days of inactivity. Just repeat
steps 3–6 above to re-link.

### Instance Stuck in "Connecting" State

```bash
# Delete and recreate
curl -X DELETE 'http://localhost:8080/instance/delete/AffiliateBot' \
  -H 'apikey: my_secure_whatsapp_api_key_123'
```

Then repeat steps 4–6.
