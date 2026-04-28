# NexusAuth: Honey Password Checker 🍯🛡️

A next-level cybersecurity application built with Flask that utilizes **Honey Passwords** to detect, isolate, and log intrusion attempts. Featuring a premium Glassmorphism UI, Rate Limiting, and IP Geolocation tracking.

## Features ✨

* **Honey Trap Authentication**: Users register a primary password and multiple "decoy" (honey) passwords.
* **Intrusion Isolation**: If a decoy password is used, the intruder is silently authenticated but diverted to a restricted "Fake Dashboard" sandbox that feeds them dummy data while thinking they have access.
* **IP Geolocation Tracking**: Unauthorized attempts using honey passwords are logged along with their physical IP geolocation (City/Country) using `ip-api.com`.
* **Rate Limiting**: Protects against automated brute-force attacks (`Flask-Limiter`). 
* **Real-time Admin Matrix**: Admins can monitor the global access logs, view threat vectors, and see exactly when and where a honey trap was triggered.
* **Premium Cybersecurity Aesthetic**: A custom responsive Glassmorphism UI featuring neon glowing accents, a live password strength checker, and smooth micro-animations.

## Tech Stack 🛠️

* **Backend:** Python, Flask, Flask-SQLAlchemy, Flask-Login
* **Database:** SQLite
* **Security:** bcrypt (for irreversible hashing), Flask-Limiter
* **Frontend:** HTML5, Vanilla CSS3 (Glassmorphism & Neon theme)

## Installation & Setup 🚀

1. **Clone the repository:**
   ```bash
   git clone https://github.com/YOUR-USERNAME/honey-password-checker.git
   cd honey-password-checker
   ```

2. **Create a virtual environment:**
   ```bash
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   # Mac/Linux:
   source .venv/bin/activate
   ```

3. **Install Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the Application:**
   ```bash
   python app.py
   ```
   *The SQLite database will automatically generate upon the first run!*

5. **Access the Portal:**
   * Visit `http://127.0.0.1:5000`
   * Register an account with the username `admin` to immediately gain Administrator privileges and view the Global Access Matrix!
