# DbGate for TOS 7

DbGate Community connects to SQL and NoSQL databases from a web browser. The TOS app uses the official DbGate 7.3.6 container image and supports x86_64 and aarch64.

1. Install the package for your TNAS architecture in App Center and open DbGate. The default URL is `http://<NAS-IP>:19210/`.
2. In Docker Manager, open a terminal in the running `dbgate` service. Read `/var/lib/tos-dbgate/home/.tos-login-password` and sign in as `tosadmin`. Only share the password with authorized users.
3. Select **Add Connection**, choose a database engine, and enter the database host and credentials. Test and save the connection. To try a local database first, choose **File → New SQLite database**.

Use the app over a trusted LAN or put it behind an HTTPS reverse proxy. The bundled endpoint uses HTTP. The databases you configure must allow connections from the NAS. Use a dedicated database account with the permissions it needs.

DbGate settings, connection records, SQLite files saved inside DbGate, locally imported files and the login password are under `/var/lib/tos-dbgate/home`, inside the TOS app's `/data` mount. Back up that directory before removing the app. For a complete cleanup, remove any preserved app-data directory after verifying your backups. External databases and their backups remain the responsibility of their administrators.

[Privacy policy](PRIVACY.md) · [DbGate project and GPL-3.0 license](https://github.com/dbgate/dbgate/tree/v7.3.6) · [DbGate documentation](https://docs.dbgate.io/dbgate/)
