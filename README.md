        # Discord-like Starter (frontend + backend + docker-compose)

        ## Quick start (local)

        1. Copy the repo or download the ZIP.
        2. (Optional) Edit `server/.env.example` -> `.env` and set `JWT_SECRET`.
        3. Build and run with Docker Compose:

           docker-compose build
           docker-compose up

        4. Open http://localhost:5173

        ## Notes

- This is a starter template. For production use HTTPS, a TURN server with proper credentials, and secure secret management.
- WebRTC will need STUN/TURN to work across NATs.
