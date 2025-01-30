### Setup Cron Job
To run the script periodically (e.g., daily), set up a cron job.

1. Open the crontab editor:
   ```bash
   crontab -e

2. Add a cron job to run the script every day at 8 AM:
   ```
   0 8 * * * /path/to/your/project/venv/bin/python3 /path/to/your/project/main.py >> /path/to/your/project/cron.log 2>&1

