### Checking Script Logs and Database Entries

1. Check logs:
- Logs are saved in `logs/application.log`. Use the following command to monitor them:
   ```bash
   tail -f logs/application.log

2. Check Database:
- Applied jobs are saved in `applications.db`. Query the database to see which jobs have been applied to:
   ```bash
   sqlite3 applications.db
   sqlite> SELECT * FROM applications;