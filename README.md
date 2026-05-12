# OpenWebUI + LiteLLM Proxy

## Arsitektur

```
┌───────────────────────────────────────────────────────────────┐
│                        Docker Network                         │
│                                                               │
│  ┌──────────┐      ┌───────────────────┐      ┌───────────┐  │
│  │  Cursor   │      │                   │      │  OpenAI   │  │
│  │  (dev)    │─────▶│     LiteLLM       │─────▶│  Claude   │  │
│  └──────────┘      │   (port 4000)      │      │  Gemini   │  │
│                    │                     │      │  dll.     │  │
│  ┌──────────┐      │   Proxy Server     │      └───────────┘  │
│  │OpenWebUI │─────▶│   + Postgres DB    │                     │
│  │(3124)    │      │                     │   1 IP ke Provider  │
│  └──────────┘      └───────────────────┘                     │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

## Alur

1. **Client** (Cursor, OpenWebUI, tool lain) → request ke **LiteLLM** (`http://<host>:4000`)
2. **LiteLLM** → meneruskan request ke **AI Provider** asli (OpenAI, Anthropic, Google, dll.)
3. **AI Provider** hanya melihat 1 IP: IP server tempat LiteLLM berjalan

## Keuntungan

| Keuntungan | Penjelasan |
|---|---|
| **1 IP ke Provider** | Semua trafik keluar dari 1 server, gampang whitelist / billing |
| **Key Management** | Manage API key di 1 tempat, bukan di tiap client |
| **Rate Limiting** | Bisa batasi request per user / per model |
| **Model Routing** | Routing model tertentu ke provider tertentu |
| **Usage Logging** | Semua request tercatat di Postgres + bisa diexport |
| **Access Control** | Bikin virtual key per user/team |

## Setup

### 1. `docker-compose.yml` (root)

Service yang dijalankan:
- **LiteLLM** — proxy server (port `4000`)
- **PostgreSQL** — database untuk nyimpen config, logs, virtual keys
- **OpenWebUI** — web interface (port `3124`)

Jalankan:

```bash
docker compose up -d
```

### 2. Config LiteLLM

Buat file `litellm/config.yaml` untuk daftarin model yang mau diproxy:

```yaml
model_list:
  - model_name: gpt-4o
    litellm_params:
      model: openai/gpt-4o
      api_key: os.environ/OPENAI_API_KEY
  - model_name: claude-sonnet-4
    litellm_params:
      model: anthropic/claude-sonnet-4-20250514
      api_key: os.environ/ANTHROPIC_API_KEY
  - model_name: gemini-2.0-flash
    litellm_params:
      model: google/gemini-2.0-flash-001
      api_key: os.environ/GEMINI_API_KEY
```

Bisa juga pake `STORE_MODEL_IN_DB=True` dan manage model via UI/API LiteLLM.

### 3. Environment Variables

Buat file `.env` di root:

```env
# --- LiteLLM ---
LITELLM_MASTER_KEY=sk-admin-key
LITELLM_SALT_KEY=sk-super-secret-salt

# AI Provider Keys
OPENAI_API_KEY=sk-xxxxx
ANTHROPIC_API_KEY=sk-ant-xxxxx
GEMINI_API_KEY=xxxxx

# Optional: Provider lain
DEEPSEEK_API_KEY=sk-xxxxx
GROQ_API_KEY=gsk-xxxxx
```

### 4. Connect Client ke LiteLLM

#### Cursor

Settings → Models → OpenAI Base URL:

```
http://<ip-server>:4000/v1
```

API Key: pake virtual key dari LiteLLM (generate via LiteLLM UI/API)

#### OpenWebUI

Udah otomatis terkoneksi ke LiteLLM via docker network (lihat `docker-compose.yml`).

### 5. Generate Virtual Key (per user/team)

Via LiteLLM API:

```bash
curl -X POST http://localhost:4000/key/generate \
  -H "Authorization: Bearer sk-admin-key" \
  -H "Content-Type: application/json" \
  -d '{
    "models": ["gpt-4o", "claude-sonnet-4"],
    "metadata": {"user": "budi"}
  }'
```

Hasilnya `key` string — bagikan ke user untuk dipasang di Cursor / tool lain.

## Cara Gonta-ganti Provider atau API Key

Cukup edit config di LiteLLM, **semua client langsung narik perubahan tanpa setup ulang**.

## Daftar Service

| Service | Port | URL |
|---|---|---|
| LiteLLM Proxy | `4000` | `http://localhost:4000` |
| LiteLLM UI | `4000` | `http://localhost:4000/ui` |
| OpenWebUI | `3124` | `http://localhost:3124` |

---

> **Catatan:** Pastikan firewall server di-set supaya cuma port `4000` dan `3124` yang bisa diakses dari luar. Postgres cukup internal docker network aja.
