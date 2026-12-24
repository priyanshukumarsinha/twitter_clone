# Twitter Sign-in Page

A copy of the Twitter (now X) welcome page, made in 2024 to learn how Django serves pages and static files.

> **Status: one page only.** The buttons do not sign anyone in, and nothing is saved. It is not connected to Twitter or X.

## What is here

- `mysite/twitter`: the page, its styles and the view that shows it
- `mysite/mysite`: Django's settings and addresses

## Run it

You need Python 3.10 or newer.

```bash
pip install "django>=5.0,<6"
cd mysite
python manage.py runserver
```

Then open `http://localhost:8000`.
