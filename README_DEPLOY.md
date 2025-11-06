# Deployment (manual) — Discord-like Starter

These are example steps to deploy the project on a VPS (Ubuntu) with Docker.

**Prepared configuration (fictional / example values)**:
- Public IP: 92.143.78.210
- Domain: discloud.app
- TURN user: appuser
- TURN password: 4Qv@uL9p#X2d
- JWT_SECRET (server .env): Rm7vZ2Q8@p1sK

## Requirements on VPS
- Ubuntu 20.04+
- Docker and docker-compose installed
- Domain discloud.app configured to point to 92.143.78.210 (A record)
- Optional: TLS certificate (Let's Encrypt)

## Steps (quick)
1. Upload project files to VPS (e.g., via scp) or clone repository.
2. On VPS, ensure ports 80, 443, 3478 (TCP/UDP) and 4000 are open in firewall.
3. (Optional) Set up reverse proxy (nginx) for TLS termination and to forward traffic to the server service on port 4000.
4. Edit `docker-compose.yml` if you need different ports or domains.
5. Start services:

   ```bash
   docker-compose build
   docker-compose up -d
   ```

6. If you use nginx + certbot, request TLS certificates for discloud.app and forward HTTPS to service(s). If you prefer to run the Node server behind nginx, change `VITE_API_URL` to `https://discloud.app` and configure nginx to proxy `/api` to http://localhost:4000.


## Notes & Recommendations
- For WebRTC to work reliably across NATs, use the TURN credentials above in client-side peer configuration (they are already configured for coturn service in compose).
- Replace JWT_SECRET with a strong secret in production and store it in a secrets manager.
- For production, consider running a reverse proxy (nginx) or load balancer and enable HTTPS with Let's Encrypt.
- Monitor logs: `docker-compose logs -f`.

