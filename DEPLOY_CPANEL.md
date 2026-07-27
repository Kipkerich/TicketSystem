# Complete cPanel Deployment Guide for TicketSystem with Neon PostgreSQL

This comprehensive guide details how to deploy the **TicketSystem** application (comprising a **React/Vite Frontend** and an **Express/Node.js/Prisma Backend**) to a standard cPanel hosting environment using **Neon Serverless PostgreSQL** as the database.

Since standard cPanel hosting often lacks native support for local PostgreSQL or limits database resources, **Neon (neon.tech)** is the absolute best, free, and highly-scalable cloud database option to pair with your cPanel hosting.

---

## Table of Contents
1. [Prerequisites](#1-prerequisites)
2. [Database Setup (Neon PostgreSQL)](#2-database-setup-neon-postgresql)
3. [Backend Deployment on cPanel](#3-backend-deployment-on-cpanel)
4. [Frontend Build & Deployment on cPanel](#4-frontend-build--deployment-on-cpanel)
5. [Connecting Frontend and Backend](#5-connecting-frontend-and-backend)
6. [Special Handling: Node.js 12 limitations & Broken NPM error](#6-special-handling-nodejs-12-limitations--broken-npm-error)
7. [Troubleshooting & Pro Tips](#7-troubleshooting--pro-tips)

---

## 1. Prerequisites

Before beginning, ensure you have:
* **cPanel Access** with:
  * **"Setup Node.js App"** feature (typically powered by CloudLinux LVE/Passenger).
  * **File Manager** or **SSH Access** (recommended for running migrations easily).
* **A Neon Account**: Register for a free account at [https://neon.tech](https://neon.tech).
* Node.js and npm installed locally on your development machine (for building the frontend).
* Domain names/subdomains configured:
  * e.g., `yourdomain.com` for the Frontend.
  * e.g., `api.yourdomain.com` (or `yourdomain.com/api`) for the Backend API.

---

## 2. Database Setup (Neon PostgreSQL)

Neon provides a fully managed serverless PostgreSQL database. It integrates seamlessly with Prisma ORM.

### Step 2.1: Create a Neon Project
1. Log into your [Neon Console](https://console.neon.tech).
2. Click **Create a Project**.
3. Choose a project name (e.g., `TicketSystem`), select your preferred cloud region (e.g., US East, Europe, or Asia closest to your cPanel hosting servers), and click **Create Project**.

### Step 2.2: Obtain Connection Strings
Once your project is created, you will see a connection string screen in the Neon dashboard.
Prisma uses two URLs for serverless databases like Neon to optimize performance and handle schema changes:

1. **Pooled Connection String (for standard runtime queries)**:
   In your Neon Dashboard, select **Connection string** -> Choose **Prisma** or **Node.js** format. Make sure **Pooled connection** is **checked** (it appends `-pooler` to the host name).
   * It looks like:
     ```text
     postgresql://alex_owner:password@ep-cool-butterfly-a5p656p1-pooler.us-east-2.aws.neon.tech/neondb?sslmode=require
     ```

2. **Direct Connection String (for schema migrations)**:
   Uncheck **Pooled connection**. This gives you the direct hostname to the database.
   * It looks like:
     ```text
     postgresql://alex_owner:password@ep-cool-butterfly-a5p656p1.us-east-2.aws.neon.tech/neondb?sslmode=require
     ```

---

## 3. Backend Deployment on cPanel

cPanel runs Node.js applications using **Phusion Passenger**. Follow these steps to configure your Express backend.

### Step 3.1: Prepare the Backend Files Locally
1. Create a ZIP file of the `backend/` folder on your local machine.
2. **Exclude** the `node_modules` folder and your local `.env` file to keep the upload clean and prevent platform-specific build issues.
3. Make sure the `prisma/` folder (containing `schema.prisma`) is included.

### Step 3.2: Upload Backend to cPanel
1. Open cPanel's **File Manager**.
2. Create a new directory outside of `public_html` (e.g., `/home/username/ticketsystem-backend`). This isolates your backend server files and environment secrets securely.
3. Upload and extract your Backend ZIP file into this directory.

### Step 3.3: Configure the Node.js Application in cPanel
1. In cPanel, search for and open **Setup Node.js App**.
2. Click **Create Application**.
3. Configure the following fields:
   * **Node.js version**: Select `v20.x` or the closest version matching your local development environment.
   * **Application mode**: `Production`.
   * **Application root**: The physical path to your uploaded backend (e.g., `ticketsystem-backend`).
   * **Application URL**: The domain or subdomain you chose for the API (e.g., `api.yourdomain.com`).
   * **Application startup file**: Set to `server.js`.
4. Click **Create**. The application virtual environment will be set up.

### Step 3.4: Configure Environment Variables for Neon
Scroll down to the **Environment variables** section in the **Setup Node.js App** dashboard and add the following keys:
* `DATABASE_URL`: Set this to your **Pooled Connection String** from Neon.
* `DIRECT_DATABASE_URL`: Set this to your **Direct Connection String** from Neon (Prisma requires a direct URL for schema migrations).
* `JWT_SECRET`: A long, secure random key (used for authenticating users).
* `NODE_ENV`: `production`
* `PORT`: `5000` (or leave blank if managed automatically by Passenger).
* `CLOUDINARY_URL` (optional, for handling file attachments).

Alternatively, you can create and edit a `.env` file inside `/home/username/ticketsystem-backend` using cPanel **File Manager**:
```env
DATABASE_URL="postgresql://alex_owner:password@ep-cool-butterfly-a5p656p1-pooler.us-east-2.aws.neon.tech/neondb?sslmode=require"
DIRECT_DATABASE_URL="postgresql://alex_owner:password@ep-cool-butterfly-a5p656p1.us-east-2.aws.neon.tech/neondb?sslmode=require"
JWT_SECRET="your-super-secret-random-key"
NODE_ENV=production
PORT=5000
```

*Note: Update `backend/prisma/schema.prisma` datasource block to support directUrl if needed:*
```prisma
datasource db {
  provider  = "postgresql"
  url       = env("DATABASE_URL")
  directUrl = env("DIRECT_DATABASE_URL")
}
```

### Step 3.5: Run Migrations and Generate Prisma Client on Neon
To create database tables and seed initial data in Neon, you must compile Prisma.

#### Option A: Using SSH (Recommended)
1. Log into your server via SSH.
2. Enter the virtual environment using the command displayed in cPanel's Node.js panel (e.g., `source /home/username/nodevenv/ticketsystem-backend/20/bin/activate && cd /home/username/ticketsystem-backend`).
3. Run the setup commands:
   ```bash
   # 1. Install dependencies
   npm install

   # 2. Run migrations to build the tables in Neon
   npx prisma migrate deploy

   # 3. Generate the Prisma Client
   npx prisma generate

   # 4. Seed database departments
   node scripts/seedDepartments.js

   # 5. Create the default admin user
   node scripts/createAdmin.js
   ```

#### Option B: Without SSH (Using cPanel UI)
1. In the **Setup Node.js App** page, click **Run npm install** to fetch and install packages.
2. Open your backend's `package.json` inside the File Manager and append a custom script:
   ```json
   "cpanel-setup": "prisma migrate deploy && prisma generate && node scripts/seedDepartments.js && node scripts/createAdmin.js"
   ```
3. Save, go back to cPanel, and click the **Run JS script** button to run `cpanel-setup`. Remove this script from `package.json` once done.

---

## 4. Frontend Build & Deployment on cPanel

The React/Vite frontend is built into static HTML, CSS, and JS. It is extremely fast and can be served directly by Apache/Nginx.

### Step 4.1: Configure and Build Locally
1. Open your local `frontend/` folder.
2. Edit or create `.env.production` (or `.env` in the root of the `frontend/` folder):
   ```env
   VITE_API_BASE_URL=https://api.yourdomain.com
   VITE_APP_NAME="Hospital IT Support"
   VITE_APP_TITLE="IT Support Ticket System"
   ```
   *(Ensure `VITE_API_BASE_URL` points exactly to your cPanel backend API domain).*
3. In your local terminal, build the project:
   ```bash
   npm install
   npm run build
   ```
4. This compiles your assets and places them in `frontend/dist/`.

### Step 4.2: Upload Frontend to cPanel
1. Create a ZIP file of the *contents* of your `frontend/dist/` folder (e.g. `index.html` and `assets/` should be at the root of the ZIP).
2. Go to cPanel **File Manager** -> **public_html** (or the document root of your subdomain/domain).
3. Upload and extract the ZIP file.

---

## 5. Connecting Frontend and Backend

### Step 5.1: SPA Routing Rewrite Rule (`.htaccess`)
Because React Router uses client-side routing, loading sub-pages like `yourdomain.com/dashboard` directly will trigger a `404 Not Found` error. Create an `.htaccess` file in `public_html` to delegate routing to `index.html`:

1. In the `public_html` directory, create a file named `.htaccess`.
2. Paste the following configuration:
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

### Step 5.2: Force HTTPS (Recommended)
To force all web traffic to use secure SSL, append this rule to the top of your `.htaccess`:
```apache
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
```

---

## 6. Special Handling: Node.js 12 limitations & Broken NPM error

If your cPanel's highest Node.js version is locked to **Node.js 12.22.9**, and you encounter the following error:
```text
/home/wamahosp/nodevenv/repositories/TicketSystem/backend/12/bin/npm: line 35: /opt/alt/alt-nodejs12/root/usr/bin/npm: No such file or directory
```
This means the server has a broken or missing global Node.js 12 symlink. Follow this strategy to completely bypass the cPanel limitations and run the latest Node.js v18 or v20 in your user space.

### Step 6.1: Use a Custom Node.js Binary in your Home Directory (Zero Conflicts, Bypasses Provider Limits)
Since you have SSH or a Terminal inside cPanel, you can download a standalone, pre-compiled modern version of Node.js directly into your user home directory. It does not require root privileges and runs flawlessly.

1. **Log in via SSH** (or open the **Terminal** tool in cPanel).
2. **Download Node.js v20** (Linux x64 binary) into your home directory:
   ```bash
   cd ~
   wget https://nodejs.org/dist/v20.11.0/node-v20.11.0-linux-x64.tar.xz
   ```
3. **Extract the archive**:
   ```bash
   tar -xf node-v20.11.0-linux-x64.tar.xz
   mv node-v20.11.0-linux-x64 node-v20
   ```
4. **Remove the downloaded archive to free up disk space**:
   ```bash
   rm -f node-v20.11.0-linux-x64.tar.xz
   ```

### Step 6.2: Configure path aliases for your Node.js v20
To make the system use your custom Node.js v20 installation globally for your user profile:

1. Open your `~/.bashrc` file in the File Manager (or run `nano ~/.bashrc` in the terminal).
2. Append the following lines to the bottom of the file:
   ```bash
   export PATH=$HOME/node-v20/bin:$PATH
   ```
3. Save and close the file.
4. Source the configuration to apply the change immediately:
   ```bash
   source ~/.bashrc
   ```
5. Confirm the version is now updated:
   ```bash
   node -v
   # Should output: v20.11.0
   npm -v
   # Should output a modern NPM version (e.g., 10.x.x)
   ```

Now, when you compile Prisma and run DB migrations via SSH, it will use Node.js 20.11.0 and avoid the server-side Node 12 errors!

### Step 6.3: Point cPanel’s Phusion Passenger to the Node v20 Binary
To make sure the web application runs on the web server with your downloaded Node.js v20 instead of the server's Node.js 12:

1. Open your backend root directory (e.g., `/home/wamahosp/repositories/TicketSystem/backend`).
2. If cPanel has configured custom passenger parameters in an `.htaccess` inside that folder, or inside the parent directory, update the `PassengerNodePlayground` or `PassengerNode` path to point directly to:
   ```text
   /home/wamahosp/node-v20/bin/node
   ```
3. Alternatively, inside cPanel’s **Setup Node.js App**, set the custom Node binary path configuration if your host's cPanel interface exposes the Startup Script Binary option.

---

## 7. Troubleshooting & Pro Tips

### 1. Prisma Client Generation Issues
* **Symptom**: "PrismaClient is not defined" or "Prisma engines could not be loaded."
* **Solution**: Ensure your cPanel hosting allocation has sufficient RAM (at least 512MB-1GB) to compile the native Prisma client during deployment. If memory is tight, you can run `npx prisma generate` locally, and upload the generated engine artifacts inside `/home/username/ticketsystem-backend/generated/`.

### 2. CORS Errors
* Ensure the backend's Express CORS middleware permits requests from your frontend domain. Ensure `backend/server.js` cors options accept incoming headers from `https://yourdomain.com`.

### 3. Native `bcrypt` Module Mismatch
* **Symptom**: Native compilation errors for `bcrypt` when start up.
* **Solution**: Delete the backend `node_modules` on cPanel, log in via SSH, activate the cPanel Node.js virtual environment, and run `npm install` directly in SSH to compile `bcrypt` on the host machine. Alternatively, you can replace `bcrypt` with `bcryptjs` in `package.json` which is written in pure JavaScript and does not require native C++ compiling.

### 4. Restarting your Server
* Anytime you update environment variables or edit backend code on cPanel, you must restart the server. Navigate to **Setup Node.js App** in cPanel and click **Restart**, or create/touch a file named `tmp/restart.txt` inside your backend root directory.
