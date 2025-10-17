# DERLINH Farm Management (local server)

Requirements:
- Node.js 16+ and npm

Install & run:
1. cd server
2. npm install
3. npm start
4. Open browser: http://localhost:3000/

Pages:
- http://localhost:3000/        -> Dashboard (enter PIN to enable actions)
- /add.html     -> Add/Edit cattle
- /records.html -> View & search
- /sales.html   -> Sales log
- /deleted.html -> Deleted logs

Notes:
- All data is written to server/data/*.json files on disk.
- Passcode (PIN) is `968100`. Enter it on dashboard to store it in session storage; all write/delete API calls use the `x-pin` header.
- For production, secure the server (HTTPS, real auth).
