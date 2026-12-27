# EduSpark V3 — full-stack starter

A responsive Flask + SQLite learning portal starter with student accounts, role-protected admin pages, study notes, PDF downloads, timed MCQ exams, progress tracking and printable achievement certificates.

## 1. Run locally

Requires Python 3.10+.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Edit `.env` and set a long random `SECRET_KEY`, a private administrator email, and a strong administrator password. Then:

```bash
python app.py
```

Open `http://127.0.0.1:5000`.

The administrator account is created from `ADMIN_EMAIL` and `ADMIN_PASSWORD` the first time the database is initialized. Change the example credentials before running.

## 2. What's included

- Student registration and password hashing
- Separate administrator role; only admin users can manage notes and questions
- CSRF token checks on POST forms
- Study notes with optional PDF upload and download
- Subject-based timed exams (10 minutes)
- Results and dashboard attempt history
- Printable certificate when a learner scores at least 70%
- Responsive layout

The sample database starts with four demo MCQs. Add more using the Admin page.

## 3. Before public deployment — important

This is a starter project, not a fully audited production service. Before inviting students:

1. Deploy behind HTTPS and set `COOKIE_SECURE=1`.
2. Set a unique, long `SECRET_KEY`; never commit `.env`.
3. Use a managed database with backups for production rather than a local SQLite file if multiple server instances are used.
4. Add email verification, password reset, login rate limiting, monitoring, and an account deletion/privacy workflow.
5. Validate uploaded PDF content with a malware scanner and consider storing uploads in private object storage.
6. Review privacy, child-safety, and data-protection requirements for your region. Collect only information you genuinely need.
7. Configure a production WSGI server (for example Gunicorn) and disable debug mode.
8. The certificate is a printable completion record, not an externally accredited qualification.
9. The language selector is not yet a complete translation system. English is the current interface language; Hindi and Manipuri note content can be added by admins.

## 4. Current limitations

- Exams use a simple 10-minute timer and server-side start time; they are practice exams, not proctored assessments.
- This starter has no public hosting URL. You must deploy it to a hosting provider.
- PDF upload extension checks are basic; production deployments need stronger file inspection.
- Admin user creation is environment-based. Do not expose administrator credentials.
