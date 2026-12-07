# Mayo Digital

Mayo Digital is a responsive website presenting digital services for private and
government organizations, alongside online learning course listings and a
registration form.

## Features

- Organization-focused digital services and e-learning course descriptions.
- Course registration form for Web Development, Cybersecurity, and Data Analysis.
- Current displayed course price: ₦150,000, reduced from ₦300,000.
- Registration requests are saved to SQLite locally or PostgreSQL when
  `DATABASE_URL` is configured.
- The form records the learner's name, email, course, course price, and
  registration time. It does not process payments.

The e-learning section is currently a course catalog and registration form; it
does not include a learning management system or course lessons.

## Run locally

Requires Python 3.8 or later. From the project directory:

```bash
python3 home.py
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000). Registrations are stored in
`registrations.db`, created automatically beside `home.py`.

To use PostgreSQL locally, install the dependency and set `DATABASE_URL` before
starting the server:

```bash
python3 -m pip install -r requirements.txt
export DATABASE_URL="your-postgresql-connection-string"
python3 home.py
```

Keep database connection strings private. Do not commit them to the repository.

## Deploy to Render

The included `render.yaml` configures a Render Python web service. To deploy:

1. Push this project to a GitHub repository.
2. Create a PostgreSQL project with a provider such as Supabase.
3. In Render, create a Blueprint from the repository and apply `render.yaml`.
4. Add the PostgreSQL connection string as the `DATABASE_URL` secret for the
   Render service, then deploy.
5. To use a custom domain, add it in the Render service settings and configure
   the DNS records Render provides with your domain registrar.

The app creates the registrations table automatically on startup. Render Free
services can sleep when idle, and free database plans may have inactivity,
backup, or retention limitations. Review the providers' current terms before
using this setup for real customer registrations. Use paid production hosting
with reliable backups and access controls for ongoing business use.
