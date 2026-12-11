# Restore FMB on new cPanel hosting

You do NOT need access to the old hosting if you have a complete SQL backup, the complete fmb-app folder (including config/.env and storage), and the public fmb.com folder (including its normal .htaccess).

This restores the site as of the backup date. It cannot recover later changes. Keep these backups private: config/.env contains secrets and your existing encryption key.

These steps put FMB directly at https://YOUR-NEW-DOMAIN.com/ on fresh cPanel hosting. Replace example names with your own. Never send anyone your passwords, bot token or encryption key.

## 1. Upload the private application

1. Open the NEW cPanel > File Manager > Home.
2. Upload/extract your fmb-app backup outside public_html.
3. Confirm the final structure is:

```text
/home/NEWUSERNAME/fmb-app/app/
/home/NEWUSERNAME/fmb-app/bin/
/home/NEWUSERNAME/fmb-app/config/.env
/home/NEWUSERNAME/fmb-app/storage/
```

Do not create fmb-app/fmb-app nesting. Do not place the private application in a public website folder. Preserve the existing storage/setup/DONE marker.

## 2. Upload the public website

1. Open the new domain's document root. On a fresh cPanel account this is normally public_html; check cPanel > Domains if different. Do not overwrite another website.
2. Upload/extract your public fmb.com backup into a private staging folder first, then copy its CONTENTS into that domain's document root.
3. For the usual public_html layout the final files are:

```text
/home/NEWUSERNAME/public_html/index.php
/home/NEWUSERNAME/public_html/.htaccess
/home/NEWUSERNAME/public_html/assets/
```

They should NOT remain inside public_html/fmb.com if you want the bank directly at the domain root.

Enable File Manager > Settings > Show Hidden Files so .htaccess is included. Use your saved NORMAL .htaccess, not the temporary maintenance version. Do not leave backup ZIPs or SQL exports in public_html. Keep access restricted during preparation; reopen after configuration is complete.

The supplied public index.php supports the normal public_html + private fmb-app layout automatically. If using a different document root and it says 'Application is not installed', the bootstrap path in index.php must point to /home/NEWUSERNAME/fmb-app/app/bootstrap.php. Do not rerun setup to fix a path error.

## 3. Create an empty database

1. New cPanel > MySQL Database Wizard (or Manage My Databases).
2. Create a database.
3. Create a database user with a strong password.
4. Add the user to that database and grant ALL PRIVILEGES on that database only.
5. Record the FULL database and user names including cPanel's account prefix, plus the password.

Never use a database belonging to another website.

## 4. Import the SQL backup

1. New cPanel > phpMyAdmin.
2. Click the NEW EMPTY database in the left sidebar.
3. Confirm its name at the top.
4. Click Import > Choose File.
5. Select your backed-up .sql file, leave format SQL, and click Import/Go.
6. Wait for the success message.

This restores all exported data: users/admin roles, accounts, balances, history, audit data, notification status, and schema_migrations. Do NOT run first-time setup or recreate the administrator.

If the import fails, STOP and save the error. Do not repeatedly import into a half-restored database or manually remove statements by guessing. For upload limits, phpMyAdmin may support a compressed .sql.gz or .sql.zip file; check its listed formats. Retry only against a clean, dedicated destination database after resolving the cause.

Optional read-only checks in phpMyAdmin > SQL:

```sql
SELECT COUNT(*) AS users_count FROM users;
SELECT COUNT(*) AS accounts_count FROM accounts;
SELECT COUNT(*) AS transactions_count FROM transactions;
SELECT version FROM schema_migrations ORDER BY version;
```

Compare with any saved backup notes. The migration records should match the backup. A current backup should include migration 0005 if it was applied before export.

## 5. Update the private configuration

Edit /home/NEWUSERNAME/fmb-app/config/.env. Update these EXISTING lines; do not add duplicate settings:

```dotenv
DB_HOST=localhost
DB_PORT=3306
DB_NAME=YOUR_NEW_FULL_DATABASE_NAME
DB_USER=YOUR_NEW_FULL_DATABASE_USERNAME
DB_PASSWORD=YOUR_NEW_DATABASE_PASSWORD
APP_BASE_URL=https://YOUR-NEW-DOMAIN.com
FMB_BASE_PATH=
TELEGRAM_MODE=off
```

Use the database hostname supplied by the new host if it is not localhost. FMB_BASE_PATH is empty because these instructions serve FMB at the domain root. Use plain text URLs without Markdown brackets or parentheses.

Preserve APP_ENCRYPTION_KEY EXACTLY as backed up, along with the other existing secrets. Losing or replacing the encryption key makes encrypted authenticator secrets unreadable. Do not copy env.example over the existing .env. Keep FMB_ENVIRONMENT=production and FMB_COOKIE_SECURE=true. Set .env permissions to 0600.

If FMB_LOG_DIR or other custom filesystem settings contain /home/acctfd8dab5d/, adjust those paths to the new account. Do not blanket-replace text in the SQL backup.

## 6. PHP, domain and HTTPS

1. cPanel > MultiPHP Manager: choose PHP 8.2 for the new domain.
2. Ensure pdo_mysql, mbstring, openssl, ctype, json, hash, iconv and curl are available. Apache needs the rewrite/header support used by the saved .htaccess.
3. Use compatible MySQL 8.0.19+ or MariaDB 10.4+ hosting. SQL dumps may still expose version/collation differences; stop on import errors rather than guessing.
4. Point the domain to the new hosting using the DNS records/nameservers supplied by that host, through whoever manages the domain's DNS.
5. Activate SSL/HTTPS for the domain. Restore the appropriate normal FMB .htaccess when ready to reopen.

Do not copy incompatible old hosting PHP-handler directives blindly. If the site shows a server error, check the new host's error log and domain PHP configuration.

## 7. Access the administrator area

Open:

```text
https://YOUR-NEW-DOMAIN.com/login
```

Sign in with the SAME administrator username and password used on the old site. The SQL import preserves administrator roles and password hashes. If MFA was enabled in the backup, use the same authenticator app/code. If you had explicitly disabled admin MFA before the backup, that preference is restored too.

Then click Admin approvals, or open:

```text
https://YOUR-NEW-DOMAIN.com/admin
```

Administrator management:

```text
https://YOUR-NEW-DOMAIN.com/admin?view=administrators
```

Telegram outbox:

```text
https://YOUR-NEW-DOMAIN.com/admin/telegram
```

The cPanel username/password is NOT your FMB administrator login. Do not create a new initial administrator or rerun setup. If the backup still contains them, the existing admin usernames discussed during setup were admin007 and 007Even; use whichever account is yours. Do not reset credentials just because the domain changed.

If you deliberately keep the app in a /fmb.com subfolder instead of the domain root, set FMB_BASE_PATH=/fmb.com and prefix all these paths with /fmb.com (for example https://YOUR-NEW-DOMAIN.com/fmb.com/admin).

## 8. Check the restored site

Before enabling the worker, confirm:

- Homepage, images and navigation work.
- Existing admin and customer logins work.
- Balances, activity and receipts match the backup.
- Uploaded/stored files are available.
- Scheduled payments and the Telegram outbox have been reviewed.

Do not approve a payment just to test restoration. If the backup is old, overdue scheduled work may exist.

If the old host is still running and you cannot access it, its worker could also still run. This restore does not stop the old server. Avoid operating two active financial copies; address the old hosting/bot access separately. Do not claim a seamless cutover from an old snapshot.

## 9. Enable notifications and background work

Use a CURRENT backup containing the final notifications-only Outbox.php/TelegramController.php and cURL Transport.php/HttpTransport.php changes. Older release ZIPs do not contain all those fixes.

1. Keep the new worker disabled until you have reviewed restored pending notifications and scheduled payments.
2. In the private .env, set TELEGRAM_MODE=live; keep the correct private bot settings.
3. Open /admin/telegram and confirm live mode has no configuration problems.
4. Add ONE permanent cPanel Cron Job, Once Per Minute (* * * * *).
5. Use the NEW host's actual PHP CLI executable and NEW home path. If that host uses ea-php82, an example command is:

```sh
/usr/local/bin/ea-php82 /home/NEWUSERNAME/fmb-app/bin/worker.php >> /home/NEWUSERNAME/fmb-app/storage/logs/worker.log 2>&1
```

Confirm that private log folder exists and is writable. Periodically archive/rotate the log. Check the first runs and the Telegram outbox for failures. Remove temporary diagnostic/test cron jobs, not unrelated jobs.

The worker BOTH sends notifications and posts due scheduled payments. TELEGRAM_MODE=off stops Telegram delivery, NOT scheduled-payment processing. Removing the worker cron stops those background runs.

Outbound notifications-only Telegram delivery does NOT require webhook registration. Make decisions after signing in to FMB, not inside Telegram.

## 10. Keep your recovery set

Retain the SQL export, complete private app, complete public files, normal .htaccess and hosting/cron notes. Store them encrypted and privately in at least two places. Never publish .env, SQL exports or live application backups on GitHub.

No old-host access is required to perform this restore. Recovery is limited to the data and secrets actually present in your backups.
