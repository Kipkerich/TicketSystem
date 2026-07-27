# Complete cPanel Deployment Guide for TicketSystem

This comprehensive guide details how to deploy the **TicketSystem** application (comprising a **React/Vite Frontend** and an **Express/Node.js/Prisma Backend**) to a standard cPanel hosting environment.

Since cPanel environments can differ, this guide addresses two main setup scenarios:
1. **Separated Domains / Subdomains (Recommended)**: Running the Backend on an Express Node.js application (e.g., `api.yourdomain.com`) and deploying the Frontend as a static build in the main domain's document root (e.g., `yourdomain.com`).
2. **Single Domain / Subfolders**: Running the Backend in a subfolder or custom port and the Frontend in the main domain root, utilizing URL rewriting via `.htaccess`.

---

## Table of Contents
1. [Prerequisites](#1-prerequisites)
2. [Database Setup (PostgreSQL)](#2-database-setup-postgresql)
3. [Backend Deployment](#3-backend-deployment)
4. [Frontend Build & Deployment](#4-frontend-build--deployment)
5. [Connecting Frontend and Backend](#5-connecting-frontend-and-backend)
6. [Troubleshooting & Pro Tips](#6-troubleshooting--pro-tips)

---

## 1. Prerequisites

Before beginning, ensure you have:
* **cPanel Access** with:
  * **"Setup Node.js App"** feature (typically powered by CloudLinux LVE/Passenger).
  * **PostgreSQL Database** support (or a remote PostgreSQL instance like Neon, Supabase, or AWS RDS, since not all shared cPanel hosts offer local PostgreSQL).
  * **File Manager** or **SSH Access** (recommended for easier command execution).
* Node.js and npm installed locally for building the frontend.
* Domain names/subdomains configured (e.g., `yourdomain.com` for Frontend and `api.yourdomain.com` for Backend).

---

## 2. Database Setup (PostgreSQL)

Prisma ORM requires a PostgreSQL database.

### Step 2.1: Create a PostgreSQL Database on cPanel
If your cPanel host supports local PostgreSQL databases:
1. Log into **cPanel** and search for **PostgreSQL Database Wizard**.
2. Create a new database (e.g., `username_ticketsystem`).
3. Create a new database user (e.g., `username_ticketuser`) with a strong password.
4. Associate the user with the database and grant **All Privileges**.

### Step 2.2: Note Your Connection URL
The connection string format is:
```text
postgresql://username_ticketuser:your_password@localhost:5432/username_ticketsystem?schema=public
```
*Note: If your host uses a non-standard port or hostname (e.g., a remote server/Supabase/Neon), replace `localhost:5432` with the appropriate hostname and port provided by your provider.*

---

## 3. Backend Deployment

cPanel usually runs Node.js applications using **Phusion Passenger**. Follow these steps to configure your Express backend.

### Step 3.1: Prepare the Backend Files Locally
Because compiling native binaries like `bcrypt` and generating Prisma client is environment-sensitive, you should prepare your files correctly.

1. Create a ZIP file of the `backend/` folder on your local machine, **excluding** `node_modules` and the local `.env` file.
2. Ensure you have the `prisma` files in `backend/prisma/` included.

### Step 3.2: Upload Backend to cPanel
1. Open cPanel's **File Manager**.
2. Create a new directory outside of `public_html` (e.g., `/home/username/ticketsystem-backend`). This secures your source code and environment variables from direct web access.
3. Upload and extract your Backend ZIP file into this directory.

### Step 3.3: Configure the Node.js Application in cPanel
1. In cPanel, search for and open **Setup Node.js App**.
2. Click **Create Application**.
3. Configure the following fields:
   * **Node.js version**: Select `v20.x` or the latest available version matching your local environment.
   * **Application mode**: `Production`.
   * **Application root**: The physical path of your uploaded backend files (e.g., `ticketsystem-backend`).
   * **Application URL**: The domain/subdomain you dedicated to the API (e.g., `api.yourdomain.com` or `yourdomain.com/api`).
   * **Application startup file**: Set to `server.js`.
4. Click **Create**. The application will start, and cPanel will create a virtual environment for it.

### Step 3.4: Configure Environment Variables
In the **Setup Node.js App** dashboard, scroll down to the **Environment variables** section and add:
* `DATABASE_URL`: Your PostgreSQL connection string (see Step 2.2).
* `JWT_SECRET`: A long, random secure key.
* `PORT`: `5000` (or leave empty if Passenger handles the port binding automatically).
* `NODE_ENV`: `production`
* `CLOUDINARY_URL` (optional, if using file attachments via Cloudinary).

Alternatively, you can create and edit a `.env` file inside `/home/username/ticketsystem-backend` using the cPanel File Manager:
```env
DATABASE_URL="postgresql://username_ticketuser:your_password@localhost:5432/username_ticketsystem?schema=public"
JWT_SECRET="your-super-secret-random-key"
PORT=5000
NODE_ENV=production
```

### Step 3.5: Run Migrations and Generate Prisma Client
To set up database tables, you must run migrations and generate the client.

#### Option A: Using SSH (Recommended)
1. Log into your server via SSH.
2. Enter the virtual environment created by cPanel (cPanel provides the activation command at the top of the "Setup Node.js App" page, which looks like: `source /home/username/nodevenv/ticketsystem-backend/20/bin/activate && cd /home/username/ticketsystem-backend`).
3. Run the following commands:
   ```bash
   # Install dependencies
   npm install

   # Generate Prisma Client (configured to compile to custom path if needed)
   npx prisma generate

   # Run DB migrations
   npx prisma migrate deploy

   # Seed departments
   node scripts/seedDepartments.js

   # Create admin user
   node scripts/createAdmin.js
   ```

#### Option B: Without SSH (cPanel UI only)
1. Go to **Setup Node.js App**.
2. Click **Run npm install** button in the dashboard to install dependencies.
3. To generate Prisma and seed data, you can add temporary scripts to `backend/package.json` under `"scripts"`:
   ```json
   "cpanel-setup": "prisma generate && prisma migrate deploy && node scripts/seedDepartments.js && node scripts/createAdmin.js"
   ```
4. Save the file, return to the **Setup Node.js App** page, restart the app, and run the `cpanel-setup` script using the **Run JS script** feature. *Remove this script afterwards for security.*

---

## 4. Frontend Build & Deployment

The React/Vite frontend is built into static HTML, JS, and CSS files, which can be served efficiently directly by Apache/Nginx on cPanel.

### Step 4.1: Configure and Build Locally
1. Navigate to the `frontend/` folder on your local machine.
2. Edit or create `.env.production` or `.env` in the root of the `frontend/` folder:
   ```env
   VITE_API_BASE_URL=https://api.yourdomain.com
   VITE_APP_NAME="Hospital IT Support"
   VITE_APP_TITLE="IT Support Ticket System"
   ```
   *(Ensure `VITE_API_BASE_URL` points exactly to your cPanel backend API domain or path configured in Step 3.3)*
3. Run the build command in your local terminal:
   ```bash
   npm install
   npm run build
   ```
4. This will generate a production-ready static bundle inside the `frontend/dist/` directory.

### Step 4.2: Upload Frontend to cPanel
1. Create a ZIP archive of the contents of the `frontend/dist/` folder (not the folder itself, but the files inside it: `index.html`, `assets/`, etc.).
2. Go to cPanel **File Manager** and navigate to your frontend target directory (usually `public_html` for your primary domain).
3. Upload the ZIP file and extract it.

---

## 5. Connecting Frontend and Backend

### Step 5.1: Handling React Router SPAs (Crucial)
Since React Router uses client-side routing, visiting a URL like `yourdomain.com/dashboard` directly will return a `404 Not Found` error from Apache. To fix this, you must configure a fallback rewrite rule.

1. Inside your frontend folder in `public_html`, look for or create a file named `.htaccess`.
2. Add the following configuration to redirect all traffic to `index.html`:
   ```apache
   <IfModule mod_rewrite.c>
     RewriteEngine On
     RewriteBase /
     RewriteRule ^index\.html$ - [L]
     RewriteCond %{REQUEST_FILENAME} !-f
     RewriteCond %{REQUEST_FILENAME} !-d
     RewriteRule . /index.html [L]
   </IfModule>
   ```
3. Save the file.

### Step 5.2: HTTPS Redirection (Recommended)
To force all traffic through HTTPS, append this block to the top of your `.htaccess` file:
```apache
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
```

---

## 6. Troubleshooting & Pro Tips

### 1. `bcrypt` compilation issues
* **Symptom**: "Error: Cannot find module './bcrypt_node.node'" or similar binary mismatch.
* **Solution**: `bcrypt` uses native C++ code which must be compiled on the server OS. If you uploaded `node_modules` from your local machine, delete `node_modules` on cPanel, log in via SSH, activate the virtual environment, and run `npm install` again. Alternatively, switch to `bcryptjs` if compilation issues persist.

### 2. Prisma Client Generation Issues
* Ensure you run `npx prisma generate` within the exact Node.js virtual environment on cPanel. If you receive an execution error, make sure your cPanel account has sufficient memory (RAM) allocated (typically at least 512MB-1GB is needed for Prisma builds).

### 3. API CORS Errors
* Ensure the backend's Express CORS middleware is configured to accept requests from your frontend domain. In `backend/server.js`, check that `cors()` options permit `https://yourdomain.com`.

### 4. Application Restart
* After editing any file in the Backend (like `server.js` or `.env`), you must restart the Node.js application in cPanel (**Setup Node.js App** -> **Restart**) for changes to take effect. Alternatively, touch a file named `tmp/restart.txt` inside your backend root directory.
