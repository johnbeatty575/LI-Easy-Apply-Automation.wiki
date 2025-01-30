What I'm sharing here is the intended order for this Wiki and a brief description of each page. 

## [[Pi Setup Instructions]]
This process involves preparing your Raspberry Pi to run the LinkedIn "Easy Apply" automation project. It includes:

- Installing the 64-bit Raspberry Pi OS.
- Updating the system and installing essential packages like `python3-pip` and `git`.
- Installing **Chromium** and **ChromiumDriver** for browser automation.
- Cloning the project repository and setting up a **Python virtual environment**.
- Configuring the project by updating `config.py` with your LinkedIn credentials and job search preferences.

## [[Automating the Script]]
This process ensures the script runs automatically at specified intervals (e.g., daily). It involves:

- Setting up a **cron job** to execute the script periodically.
- Adding a cron job entry to run the script at a specific time (e.g., 8 AM daily).
- Redirecting the script’s output to a log file (`cron.log`) for monitoring.

## [[Monitoring the Script]]
This process involves tracking the script’s progress and results. It includes:

- Checking the **application logs** (`logs/application.log`) to monitor actions and errors.
- Querying the **SQLite database** (`applications.db`) to view applied jobs.
- Using tools like `htop` to monitor system performance (CPU and memory usage).
