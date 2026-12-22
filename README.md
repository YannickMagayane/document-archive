# Archivage de documents

Application d'archivage électronique : catégories, documents physiques et numériques, rapports et journal d'audit.

## Fonctionnalités

- Catégories d'archives
- Archives numériques et documents physiques
- Rapports
- Journal d'audit des actions (django-auditlog)

## Technologies

Django 5.0.6, SQLite

## Lancer le projet en local

```bash
git clone https://github.com/YannickMagayane/valeur.git
cd valeur/archivage
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## Organisation du code

- `archivage/`

## Auteur

**Yannick Magayane**, ingénieur logiciel et data scientist à Lubumbashi (RD Congo)

- E-mail : [yannickmagayaneyannick@gmail.com](mailto:yannickmagayaneyannick@gmail.com)
- LinkedIn : [yannick-magayane](https://www.linkedin.com/in/yannick-magayane-8509ba1ab/)
- GitHub : [YannickMagayane](https://github.com/YannickMagayane)
