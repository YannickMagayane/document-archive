# Document Archive

Electronic archiving app: categories, physical and digital records, reports and an audit log.

## Features

- Archive categories
- Digital archives and physical documents
- Reports
- Audit log of user actions (django-auditlog)

## Tech stack

Django 5.0.6, SQLite

## Run it locally

```bash
git clone https://github.com/YannickMagayane/document-archive.git
cd document-archive/archivage
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## Code layout

- `archivage/`

## Author

**Yannick Magayane**, software engineer and data scientist in Lubumbashi, DR Congo

- Email: [yannickmagayaneyannick@gmail.com](mailto:yannickmagayaneyannick@gmail.com)
- LinkedIn: [yannick-magayane](https://www.linkedin.com/in/yannick-magayane-8509ba1ab/)
- GitHub: [YannickMagayane](https://github.com/YannickMagayane)
