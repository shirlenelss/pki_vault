# Vault Basic

![Vault](img.png)

A local **HashiCorp Vault** setup using Docker Compose, providing two isolated Vault instances — `dev` and `sandbox` — for local development and experimentation.

---

## 📁 Project Structure

```
vault_basic/
├── docker-compose.yml          # Docker Compose configuration
├── config/
│   ├── docker-dev.hcl          # Vault config for dev instance (port 8200)
│   └── docker-sandbox.hcl      # Vault config for sandbox instance (port 8201)
└── vault-data/
    ├── dev/                    # Persistent storage for dev Vault
    └── sandbox/                # Persistent storage for sandbox Vault
```

---

## 🚀 Getting Started

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

### Start the Vault instances

```bash
docker compose up -d
```

### Stop the Vault instances

```bash
docker compose down
```

---

## 🔧 Vault Instances

| Instance | Container       | Port | UI URL                    |
|----------|----------------|------|---------------------------|
| Dev      | `vault-dev`     | 8200 | http://localhost:8200/ui  |
| Sandbox  | `vault-sandbox` | 8201 | http://localhost:8201/ui  |

Both instances run with:
- **File-based storage** (persisted under `./vault-data/`)
- **TLS disabled** (suitable for local use only)
- **Vault UI enabled**

---

## 🔑 Initializing Vault

Each Vault instance must be initialized before use. Run the following for each instance:

**Dev:**
```bash
docker exec -it vault-dev vault operator init
```

**Sandbox:**
```bash
docker exec -it vault-sandbox vault operator init
```

Save the **Unseal Keys** and **Root Token** printed after initialization.

### Unseal Vault

After every restart, Vault starts in a sealed state and must be unsealed:

```bash
# Dev (repeat 3 times with different unseal keys)
docker exec -it vault-dev vault operator unseal

# Sandbox (repeat 3 times with different unseal keys)
docker exec -it vault-sandbox vault operator unseal
```

---

## ⚙️ Configuration

Each instance is configured via an HCL file mounted into the container:

- `config/docker-dev.hcl` — Dev instance on port `8200`
- `config/docker-sandbox.hcl` — Sandbox instance on port `8201`

Both configs use the `file` storage backend and disable TLS for local development convenience.

---

## ⚠️ Security Notice

> This setup is intended for **local development and testing only**.  
> TLS is disabled and secrets are stored in plain file storage.  
> **Do not use this configuration in production.**
