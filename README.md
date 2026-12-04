# Peregrine — A Web-Based Text File Browser

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-In%20Development-orange.svg)]()

## 📄 Overview

Peregrine is a lightweight, web-based file browser designed specifically for managing and uploading text documents to a remote server. Inspired by the simplicity of services like Dropbox, Peregrine focuses exclusively on plain text files (e.g., `.txt`, `.md`, `.log`, `.csv`, etc.), providing a streamlined interface for users who need reliable access to their textual data without the overhead of handling binary file types.

Built with **Fastify** and **ssh2**, Peregrine connects securely to a remote server via SSH/SFTP, offering a server-rendered web UI for browsing, viewing, uploading, and downloading text files — all without requiring any client-side framework.

## ✨ Features

- **Web-Based Interface** — Access your files directly from any modern browser.
- **Text-Only Focus** — Optimized for plain text documents; binary files are rejected at upload via extension whitelist + null-byte sniffing.
- **Remote Server Integration** — Securely connects to and manages files on a remote server over SSH/SFTP with host key pinning.
- **Intuitive File Browser** — Navigate directories, view file contents with syntax highlighting, and manage your document library.
- **Upload Functionality** — Simple drag-and-drop or selection interface for uploading new text documents, with conflict detection (409 on duplicates).
- **Streaming I/O** — Files are streamed to/from the remote server; nothing is buffered entirely in memory.
- **Server-Rendered UI** — Built with Nunjucks templates; no SPA router, no React/Vue/Svelte.

## 🛠 Tech Stack

> ⚠️ Verify each with `npm view <pkg> version` before coding. Versions below are the latest stable as of early 2025. Flag any that differ.

| Package | Pinned Version | Notes |
|---------|---------------|-------|
| Node.js | `^24.0.0` (LTS) | Set `"engines": { "node": ">=24.0.0 <25" }` in package.json; ESM only (`"type": "module"`) |
| fastify | `^5.31.0` | Requires Node 20+ ✅ |
| @fastify/cors | `^11.0.0` | — |
| @fastify/helmet | `^13.0.0` | Security headers |
| @fastify/rate-limit | `^10.2.0` | Global + per-endpoint rate limiting |
| @fastify/multipart | `^9.0.0` | Streaming uploads, no buffering |
| @fastify/static | `^8.1.0` | Static file serving for CSS/JS assets |
| @fastify/view | `^10.0.0` | Server-side rendering with Nunjucks |
| Nunjucks | `^3.2.4` | Template engine (Jinja-like syntax) |
| @fastify/env | `^5.0.0` | Env var validation via Joi/Zod schema |
| @fastify/swagger | `^9.4.0` | OpenAPI spec generation |
| @fastify/swagger-ui | `^5.2.0` | Swagger UI endpoint at `/documentation` |
| @fastify/basic-auth | `^9.0.0` | HTTP Basic auth over TLS (global onRequest hook) |
| ssh2 | `^1.17.0` | Persistent SSH connection with SFTP multiplexing |
| pino-pretty | `^13.0.0` | Dev-only: prettified console logs |
| vitest | `^3.0.0` | Unit + integration test runner |

**Dropped:** `undici` (Node 24 has built-in fetch/agent).  
**Added:** `pino-pretty` (devDependency), `vitest` (test framework).

### Key Decisions

| # | Decision | Rationale |
|---|----------|-----------|
| 1 | **@fastify/basic-auth** for authentication | Local web app; HTTP Basic over TLS is simpler than JWT token management. No refresh/expiration logic needed. Deny by default — no route is accessible without valid credentials. |
| 2 | **Nunjucks** as template engine | Jinja-like syntax is expressive for server-rendered directory listings and file viewers. SPA cut entirely — server-rendered HTML drives the UI. |
| 3 | Content API = **JSON with 5 MB cap** | Files exceeding 5 MB return a 413 error directing the client to use `/api/download/*`. Avoids dual semantics and keeps the API consistent. |
| 4 | One persistent ssh2 connection + exponential backoff reconnect | A single SSH session is kept alive; SFTP channels are multiplexed over it. On disconnect, reconnect with 1s → 2s → 4s → 8s → max 30s backoff. |
| 5 | Host key verification via pinned fingerprint | Stored in `SSH_HOST_FINGERPRINT` env var (SHA-256 hex). The ssh2 `hostVerifier` callback rejects any mismatch. Prevents MITM attacks. |

## 🚀 Getting Started

### Prerequisites

- **Node.js** ≥ 24.0.0 (LTS)
- Access to a remote server with SSH/SFTP enabled
- An SSH private key (ed25519 or RSA) for authentication

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/peregrine.git
   cd peregrine
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configuration:**
   Copy the example environment file and fill in your values:
   ```bash
   cp .env.example .env
   ```

   Required environment variables:

   | Variable | Description | Example |
   |----------|-------------|---------|
   | `REMOTE_HOST` | Remote server address | `192.168.1.100` |
   | `REMOTE_PORT` | SSH port (default 22) | `22` |
   | `REMOTE_USER` | SSH username | `deploy` |
   | `REMOTE_ROOT` | Root directory on remote server | `/home/deploy/files` |
   | `SSH_KEY_PATH` | Path to SSH private key file | `./ssh/id_ed25519` |
   | `SSH_HOST_FINGERPRINT` | SHA-256 hex fingerprint of the remote host key | `SHA256:abc123...` |
   | `BASIC_AUTH_USER` | Web UI username | `admin` |
   | `BASIC_AUTH_PASS` | Web UI password | `s3cur3p@ss` |
   | `UPLOAD_MAX_SIZE` | Max upload size in bytes (default 10 MB) | `10485760` |

4. **Run the application:**
   ```bash
   npm start
   # or in development mode:
   NODE_ENV=development npm start
   ```

   The server will be available at `http://localhost:3000`.

## 📂 Usage

Once the server is running, navigate to `http://localhost:3000` (or your configured URL) in your web browser.

### Basic Operations

- **Browse** — Click on directories to view their contents. Supports recursive listing with configurable depth limits (`?recursive=true&maxDepth=3`).
- **View** — Click on a text file name to display its content directly in the browser with syntax highlighting (Prism.js).
- **Upload** — Drag and drop text files onto the main interface, or use the "Upload" button to select from your local machine. Binary files are rejected.
- **Download** — Click the download link next to any file to save it locally as a streaming attachment.

### API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/files/*` | Wildcard directory listing (JSON array of `{ name, type, size, modified }`) |
| `GET` | `/api/content/*` | File content as JSON (5 MB cap; returns 413 for larger files) |
| `GET` | `/api/download/*` | Streaming file download with `Content-Disposition: attachment` |
| `POST` | `/api/upload` | Multipart streaming upload (text-only, conflict detection) |
| `GET` | `/api/health` | Health check — `{ status: "ok", connected: true }` |
| `GET` | `/documentation` | Swagger UI for API documentation |

**Query Parameters:**
- `?recursive=true&maxDepth=3&maxItems=1000` — recursive listing with limits
- `?textOnly=true` — filter to text file extensions only

## 🔒 Security

Peregrine follows a **deny-by-default** security model:

- **Authentication** — HTTP Basic Auth over TLS is applied globally via an `onRequest` hook. No route is accessible without valid credentials.
- **Path Sanitization** — All user-supplied paths are validated against directory traversal attacks: null byte rejection, URL-decoded `..` detection, symlink resolution via `sftp.realpath()`, and prefix verification against `REMOTE_ROOT`.
- **Host Key Pinning** — The remote SSH server's host key fingerprint is pinned in `SSH_HOST_FINGERPRINT`. Any mismatch is rejected immediately, preventing MITM attacks.
- **Rate Limiting** — Global rate limit (100 req/min) with tighter limits on the upload endpoint (10 req/min).
- **Content-Type Validation** — Uploads are validated by extension whitelist + null-byte sniffing of the first 8 KB. Binary files are rejected with 415 Unsupported Media Type.
- **Security Headers** — Helmet middleware enforces modern security headers (HSTS, X-Frame-Options, CSP, etc.).

## 🐳 Docker

Peregrine supports a multi-stage Docker build:

```bash
# Build the image
docker build -t peregrine .

# Run with docker-compose
docker compose up
```

The `docker-compose.yml` mounts SSH keys and known_hosts read-only:
```yaml
volumes:
  - ./ssh/id_ed25519:/keys/id_ed25519:ro
  - ./ssh/known_hosts:/keys/known_hosts:ro
```

The production image runs as a non-root user (`USER node`) and excludes dev dependencies.

## 🧪 Testing

| Type | Tool | Details |
|------|------|---------|
| Unit tests | Vitest | Path sanitization, validators, config parsing. Mock ssh2/SFTP with manual mocks or `vitest-mock-extended`. |
| Integration tests | Vitest + dockerized SFTP | Spin up `atmoz/sftp:latest` via `docker-compose.test.yml` in CI and test harness. Test real SFTP operations (list, read, write). |
| CI pipeline | GitHub Actions | Every push: lint → unit tests → integration tests (with SFTP container) → build Docker image. |

```bash
# Run unit tests
npm run test:unit

# Run integration tests
npm run test:integration

# Run all tests
npm test
```

## 🏗 Architecture & Implementation Phases

Peregrine is built in seven incremental phases, each on its own feature branch:

### Phase 1 — Foundation, Auth & Path Safety (`feat/01-foundation-auth-safety`)
- Project scaffolding (ESM, `.gitignore`, `package.json` with engines)
- Fastify app factory with security plugins (helmet, cors, rate-limit)
- Configuration system with env var validation (`@fastify/env`)
- Global basic-auth via `onRequest` hook (deny by default)
- Path sanitization module (`resolveSafePath`) with unit tests

### Phase 2 — Persistent SSH Connection & Host Key Verification (`feat/02-ssh-persistent-connection`)
- Single persistent ssh2 connection with SFTP channel multiplexing
- Exponential backoff reconnect (1s → 2s → 4s → 8s → max 30s)
- Host key verification via pinned SHA-256 fingerprint
- Keepalive interval (30s) to prevent idle disconnects
- Health check endpoint (`GET /api/health`)

### Phase 3 — File Browsing API (`feat/03-file-browsing`)
- Wildcard directory listing (`GET /api/files/*`)
- Recursive listing with depth/item limits
- Text-only filter by extension whitelist
- File metadata (name, type, size, modified date)

### Phase 4 — Content API & Download (`feat/04-content-download`)
- JSON content endpoint with 5 MB cap (`GET /api/content/*`)
- Streaming download endpoint (`GET /api/download/*`)
- MIME type detection by file extension

### Phase 5 — Upload System (`feat/05-upload`)
- Multipart streaming upload (`POST /api/upload`)
- SFTP write with exclusive flag (409 Conflict on duplicates)
- Extension whitelist + null-byte sniffing for binary rejection
- Per-request size limits and timeouts

### Phase 6 — Web UI (`feat/06-web-ui`)
- Nunjucks server-rendered templates (base, browser, viewer views)
- Directory listing with breadcrumb navigation
- File content viewer with Prism.js syntax highlighting
- Drag-and-drop upload zone
- Static assets (CSS + minimal JS for form handling)

### Phase 7 — Polish, Docker & CI (`feat/07-polish-docker-ci`)
- Graceful shutdown (SIGTERM/SIGINT handling)
- Structured Pino logging with request IDs
- Multi-stage Dockerfile + docker-compose
- GitHub Actions CI pipeline
- Swagger API documentation

**Total estimated development time: 19–26 hours.**

## 📁 Project Structure

```
peregrine/
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── package.json
├── README.md
├── vitest.config.js
├── src/
│   ├── app.js              # Fastify app factory
│   ├── config.js           # Env + schema validation (@fastify/env)
│   ├── server.js           # Entry point (listen, graceful shutdown)
│   ├── plugins/
│   │   ├── security.js     # Helmet, CORS, rate limiting
│   │   ├── logger.js       # Pino logging (+ pino-pretty in dev)
│   │   └── auth.js         # @fastify/basic-auth + global onRequest hook
│   ├── routes/
│   │   ├── files.js        # GET /api/files/* (wildcard listing)
│   │   ├── content.js      # GET /api/content/* (JSON, 5MB cap)
│   │   ├── download.js     # GET /api/download/* (streaming)
│   │   └── upload.js       # POST /api/upload (multipart streaming)
│   └── utils/
│       ├── path.js         # resolveSafePath(root, userPath) — unit tested
│       └── validators.js   # File type whitelist + content sniffing
├── test/
│   ├── unit/
│   │   └── path.test.js    # resolveSafePath edge cases
│   └── integration/        # SFTP mock or dockerized atmoz/sftp
└── templates/              # Nunjucks templates (server-rendered)
    ├── base.njk            # HTML skeleton, CSS link
    ├── browser.njk         # Directory listing view
    └── viewer.njk          # File content viewer
```

## 🤝 Contributing

We welcome contributions! If you have ideas for new features, bug fixes, or performance improvements, please feel free to:

1. Fork the repository.
2. Create a new branch (`git checkout -b feature/Amazing-feature`).
3. Commit your changes (`git commit -m 'Add some amazing feature'`).
4. Push to the branch (`git push origin feature/Amazing-feature`).
5. Open a Pull Request.

## 📜 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
