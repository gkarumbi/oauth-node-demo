# OAuth 2.0 Authorization Code + PKCE Demo

A three-server Node.js demo of the OAuth 2.0 Authorization Code flow with PKCE, JWT access tokens (RS256), refresh tokens, and a JWKS endpoint.

## Architecture

```
┌─────────────────┐        ┌─────────────────┐        ┌──────────────────┐
│   Client App    │        │   Auth Server   │        │ Resource Server  │
│  :4000          │        │  :3000          │        │  :5000           │
│                 │──────▶ │  /authorize     │        │                  │
│  /login         │        │  /token         │        │  /api/profile    │
│  /callback      │◀────── │  /.well-known/  │◀────── │  (JWT-protected) │
│  /profile       │        │   jwks.json     │        │                  │
│  /refresh       │        │                 │        │                  │
└─────────────────┘        └─────────────────┘        └──────────────────┘
```

## Flow

1. User visits `http://localhost:4000` and clicks **Login**
2. Client generates a PKCE `code_verifier` + `code_challenge` (S256) and `state`, stores them in cookies
3. Client redirects to Auth Server `/authorize`
4. Auth Server validates the request and auto-approves (demo only), issues an authorization code, redirects back to `/callback`
5. Client exchanges the code + `code_verifier` for an access token and refresh token at `/token`
6. Client stores tokens as httpOnly cookies and redirects to `/profile`
7. `/profile` calls Resource Server `/api/profile` with the Bearer token
8. Resource Server fetches the public key from the Auth Server's JWKS endpoint, verifies the JWT, and returns the protected data

## Prerequisites

- Node.js 18+
- An RSA key pair in `auth-server/` (see [Key Generation](#key-generation))

## Key Generation

The PEM files are not included in the repo. Generate them once before starting:

```bash
cd auth-server

# Generate private key
openssl genrsa -out private.pem 2048

# Convert to PKCS8 format (required by jose)
openssl pkcs8 -topk8 -inform PEM -outform PEM -nocrypt -in private.pem -out private_pkcs8.pem
cp private_pkcs8.pem private.pem   # auth-server uses private.pem

# Extract public key
openssl rsa -in private.pem -pubout -out public.pem
```

## Setup

Install dependencies for each server:

```bash
cd auth-server && npm install
cd ../client-app && npm install
cd ../resource-server && npm install
```

## Running

Start all three servers in separate terminals:

```bash
# Terminal 1 — Auth Server
cd auth-server && node index.js

# Terminal 2 — Resource Server
cd resource-server && node index.js

# Terminal 3 — Client App
cd client-app && node index.js
```

Then open **http://localhost:4000** in your browser.

## Endpoints

### Auth Server (port 3000)

| Method | Path | Description |
|--------|------|-------------|
| GET | `/authorize` | Authorization endpoint — validates client, issues code |
| POST | `/token` | Token endpoint — exchanges code or refresh token for JWT |
| GET | `/.well-known/jwks.json` | Public keys for JWT verification |

### Client App (port 4000)

| Method | Path | Description |
|--------|------|-------------|
| GET | `/` | Home page |
| GET | `/login` | Starts the OAuth flow |
| GET | `/callback` | Receives the authorization code, exchanges for tokens |
| GET | `/profile` | Calls the resource server with the access token |
| GET | `/refresh` | Uses the refresh token to get a new access token |

### Resource Server (port 5000)

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/profile` | Protected endpoint — requires valid Bearer JWT with `api.read` scope |

## Token Details

- **Access token**: RS256-signed JWT, 15-minute expiry, audience `demo-client`, issuer `http://localhost:3000`
- **Refresh token**: random opaque token stored in-memory on the auth server
- **Scopes requested**: `api.read openid profile email`

## Registered Client

The auth server has one hardcoded client:

```js
client_id:    "demo-client"
redirect_uri: "http://localhost:4000/callback"
```
