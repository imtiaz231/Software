# Shop Manager - Software for Hardware & Electronic Shops

A multi-shop (SaaS) web application. Each shop registers itself, pays through HBL or JazzCash, and once the admin
approves the payment it gets 1 month or 1 year of access. Every shop's data is completely separate.

**Stack:** Node.js (Express) + SQLite (SQL) + React + TypeScript (Vite) + Python (backup/export tools) + HTML/CSS/JS.

## Features

**For shops**
- **Register** with shop name, address, phone number, password and **logo**. The phone number is the login ID.
- **Forgot password?** link on the login page: the shop sends a reset request to the admin (no email needed).
- **Dashboard:** today / this month / all-time sales, profit and purchases, plus a daily summary of the last 30 days.
- **Dealers:** register Hardware or Electronic dealers (name, company, phone).
- **Purchases:** choose dealer type -> choose dealer -> add items (name, qty, price). Date and bill number
  (PB-0001, PB-0002 ...) are automatic. Every bill is stored separately and the combined total of all bills is shown
  (also split into Hardware / Electronic).
- **Supplier bill photo:** when saving a purchase you can add a **photo of the dealer's paper bill** (take it with the phone camera or
  choose a file). Big phone photos are shrunk automatically before upload. Each purchase shows *Photo attached / No photo*; open **View** to
  see the photo full size, **attach or replace** it later, and optionally include it on the printout. Photos are stored privately
  (`server/data/bills`, not reachable by URL) and only the shop that owns the bill can open them.
- **Sales:** choose category -> add items -> enter profit. Date and bill number (SB-0001 ...) are automatic.
  Every bill is stored separately; total sales and total profit are shown together. Filter by date range and category.
- **Customers (credit ledger / udhaar / khata):** register a customer (name, phone), then:
  - **Give goods on credit:** add the items and prices; optionally enter an amount **paid now**, and optionally tick
    *Also record as a sale bill* so the sale also appears in Sales totals and profit. Whatever is unpaid is added to the balance.
  - **Receive payment:** enter what the customer paid (or tap *Full balance*). The remaining balance is shown at once; when it
    reaches zero the account is **settled** and the customer has no dues. A payment can never be larger than the balance.
  - **Find a customer by name or phone**, or show only customers with a **balance due**. The page shows the total owed by all customers.
  - Every credit (CR-0001...) and payment (PY-0001...) gets a reference number and is kept in a **statement with a running balance**.
    Entries are never deleted: a mistake is **voided with a reason** and stays visible. Voiding a credit that created a sale bill also cancels that bill.
  - **View / Print statement**, one-tap **Call**, and a **WhatsApp reminder** with the amount due.
- **Works as a mobile app:** a phone-friendly layout (bottom tab bar, big touch targets, bills shown as cards), and the site can be
  **installed on the home screen** like a normal app (see "Install on a phone" below).
- **View and print:** every bill has a **View** button (invoice with shop logo/name/address, optional profit line).
  **View / Print report** opens a preview of the currently filtered list (date + category) before you print it.
- Bills cannot be deleted, so the records always stay intact. Each shop has its own activity history.
- **Subscription page:** buy **any number of months from 1 to 12** (total = months x the monthly price, e.g. 5 months = 5 x Rs 15,000). It shows the total and the exact expiry date, the HBL / JazzCash account details, and takes the transaction ID and screenshot.

**For the admin**
- Overview (active / expired / blocked shops, pending payments, income).
- Payments: check the screenshot, then **Approve** (the bought months are added automatically, on top of any remaining time) or Reject.
- Shops: +1 month / + Months (1-60) / + Days, revoke access, block / unblock, **reset the password of any account**.
- **Password requests:** see every "Forgot password" request, set a temporary password (a random one is suggested) and tell the shop owner by phone / WhatsApp. The shop is forced to choose its own password at the next login.
- **Maintenance mode:** when ON, every shop sees a "Under maintenance" message while the admin panel keeps working.
- Settings: price per month (default Rs 15,000), HBL / JazzCash account details, support phone, admin password.
- Activity history for all shops.

> **About payments:** payments are verified manually. The shop sends its transaction ID / screenshot and you confirm it in
> your own HBL / JazzCash account before approving. Fully automatic payment needs a JazzCash / HBL **merchant account and
> API credentials**; once you have them, a payment callback can be added in `server/src/routes/shop.js`.

## Folder structure
```
server/   Express API, schema.sql (SQL tables), uploads, scripts/smoke.js (test)
client/   React + TypeScript (Vite). The build is copied to server/public
tools/    Python: backup.py, export_csv.py
run.sh, run.bat, Dockerfile, docker-compose.yml, ecosystem.config.js, deploy-nginx.conf.example
```

## 1) Run it locally (Windows / Mac / Linux)
Requirements: Node.js 22 or 24 LTS (nodejs.org). Python 3 is only needed for the tools.

**Easiest way (installs packages, builds and starts everything):**
- Windows: double-click `run.bat` (or run `run.bat` in a terminal)
- Mac / Linux / Git Bash: `./run.sh`
- Development mode (auto-reload): `run.bat dev` or `./run.sh dev` -> http://localhost:5173

Then open http://localhost:4000. Manual way:

```bash
npm run setup                       # install packages in both folders
cp server/.env.example server/.env  # Windows: copy server\.env.example server\.env
# edit server/.env: set JWT_SECRET and ADMIN_PASSWORD
npm run build && npm start          # -> http://localhost:4000
```
Admin login: the `ADMIN_USERNAME` / `ADMIN_PASSWORD` from `server/.env` (type the username in the login box).
Shop login: the shop's phone number + password.

**Tests:** start the server, then run `npm test` in another terminal (checks registration, payment approval, bill
numbering, totals, filters, maintenance mode). If you changed the admin password: `ADMIN_PASSWORD=yourpassword npm test`.

**First-time setup:**
1. Log in as admin -> *Settings & Maintenance* -> enter the fees, HBL account and JazzCash number, then save.
2. Change the admin password.
3. Register a test shop, submit a payment, approve it under *Payments* and walk through the whole flow.

## 2) Go live on the internet - two options

### Option A: VPS (DigitalOcean / Hetzner / any Ubuntu 22.04+ server)
```bash
sudo apt update && sudo apt install -y nginx certbot python3-certbot-nginx python3 build-essential
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash - && sudo apt install -y nodejs
sudo npm i -g pm2

# upload / extract the project on the server, then:
cd shop-manager
npm run setup && npm run build
cp server/.env.example server/.env && nano server/.env
#   NODE_ENV=production
#   JWT_SECRET=<long random string>    ADMIN_PASSWORD=<strong password>
#   DATA_DIR=/var/lib/shopmanager      (sudo mkdir -p /var/lib/shopmanager && sudo chown $USER /var/lib/shopmanager)
pm2 start ecosystem.config.js && pm2 save && pm2 startup

# point your domain's A record to the server IP, then enable HTTPS:
sudo cp deploy-nginx.conf.example /etc/nginx/sites-available/shopmanager   # edit the domain inside
sudo ln -s /etc/nginx/sites-available/shopmanager /etc/nginx/sites-enabled/ && sudo nginx -t && sudo systemctl reload nginx
sudo certbot --nginx -d yourdomain.com
```

### Option B: Docker
```bash
JWT_SECRET=$(openssl rand -hex 32) ADMIN_PASSWORD='StrongPassword1' docker compose up -d --build
```
Data lives in the `shopdata` volume. Put nginx + certbot in front of it (as above) for HTTPS.
On Render / Railway / Fly.io the Dockerfile also works, but you **must attach a persistent disk** (mount path `/data`),
otherwise the database is wiped on every redeploy.

## 3) Install on a phone (PWA)
The website is a Progressive Web App, so there is nothing to publish to an app store.
- **Android (Chrome):** open your live site -> tap **Install the app** on the login page (or the browser menu -> *Install app / Add to Home screen*).
- **iPhone (Safari):** open the site -> tap **Share** -> **Add to Home Screen**.
- The app then opens full screen with its own icon. Business data is always loaded live from your server, so an internet connection is
  needed to save or view records (when offline the app shows a notice).
- **HTTPS is required** for installing on phones (the certbot step in the deployment guide provides it). `localhost` also works for testing.
- After you deploy a new version, phones pick it up automatically the next time they open the app online.
- To change the app icon or name, edit `client/public/manifest.webmanifest` and the files in `client/public/icons/`.

## 4) Updating a running copy (keep your data)
Your shops, bills and customers live in `server/data` and your settings in `server/.env`. Updates never contain those two, so:
1. Stop the running server and **copy `server/data` somewhere safe** (a backup).
2. Extract the new zip **over** the old folder (choose "Replace files"). Do not delete `server/data` or `server/.env`.
3. Start it again (`run.bat` / `./run.sh`; it rebuilds the screens automatically). The database upgrades itself on start.

## 5) Day-to-day operations
- **Backup:** `python3 tools/backup.py --data-dir /var/lib/shopmanager` (saves the database, logos/screenshots and the supplier bill photos)
  (cron: `0 2 * * * cd ~/shop-manager && python3 tools/backup.py --data-dir /var/lib/shopmanager`). Also copy backups to another place.
- **Export a shop's data to Excel/CSV:** `python3 tools/export_csv.py --shop-phone 03001234567`
- **A shop forgot its password:** it clicks *Forgot your password?* on the login page. You see the request under *Password requests* (or reset it directly from *Shops*).
- **Forgot the admin password:** `cd server && node scripts/reset-admin.js admin NewPassword123`
- **Updating:** turn Maintenance ON in Settings, upload the new code, run `npm run build && pm2 restart shop-manager`, turn Maintenance OFF.

## 6) Security checklist before going live
- [ ] `JWT_SECRET` is long and random, `ADMIN_PASSWORD` is strong (in production the server refuses to start without them).
- [ ] HTTPS (certbot) is enabled.
- [ ] A nightly backup is running and you have tested a restore.
- [ ] Server firewall allows only ports 22, 80 and 443.
- [ ] Payment screenshots are stored in `/uploads` with random file names. For extra privacy, serve them only through an admin-only route.

## 7) Growing further
- SQLite comfortably handles roughly 100-300 shops on one server. Beyond that, move to PostgreSQL (queries are plain SQL;
  only `server/src/db.js` and the query placeholders need changes).
- Possible additions: Urdu (RTL) interface, SMS / WhatsApp expiry reminders, stock tracking.
