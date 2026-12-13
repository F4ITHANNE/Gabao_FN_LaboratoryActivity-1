# Web Guestbook (Week 13 - Django Views & Form Handling)

## How to run
1. Open a terminal inside this folder (where `manage.py` is).
2. `python -m venv venv`
3. Windows: `venv\Scripts\activate`  |  Mac/Linux: `source venv/bin/activate`
4. `pip install -r requirements.txt`  (needs Python 3.12 or newer)
5. `python manage.py migrate`
6. `python manage.py runserver`
7. Open http://127.0.0.1:8000/

Django Admin (optional): `python manage.py createsuperuser`, then open /admin/.

Run tests: `python manage.py test`

## Main files
- `guestbook/models.py` - Entry model
- `guestbook/forms.py` - EntryForm (ModelForm)
- `guestbook/views.py` - GET/POST handling
- `guestbook/templates/guestbook.html` - CSRF-protected form
- `guestbook/static/guestbook/style.css` - sage green design
