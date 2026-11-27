<p align="center">
  <img src="CoffeeTasting/base/static/base/img/Logo-home.png" alt="Coffee Bean Collector logo" width="380">
</p>

<p align="center">
  Een Django-webapp om koffiebonen te verzamelen, proefsessies vast te leggen<br>
  en je ervaringen te delen met andere koffieliefhebbers.
</p>

<p align="center">
  <img src="docs/home.png" alt="Homepagina van Coffee Bean Collector" width="760">
</p>

---

## Functies

**Voor iedereen**
- 📰 **Nieuwsfeed** met alle proefsessies van alle gebruikers, van nieuw naar oud
- ☕ **Koffiebonen bekijken**: land van herkomst, brander, oogstseizoen, of de boon leverbaar is en hoe vaak hij geproefd is
- 👤 **Openbare profielen** met de proefsessies van een gebruiker

**Als ingelogde gebruiker**
- 🔐 Registreren, inloggen, uitloggen en je wachtwoord wijzigen
- ✏️ Je profiel bewerken: naam, woonplaats, geboortedatum en favoriete zetmethode (espresso, filter, French press, AeroPress en meer)
- 📝 **Proefsessies** toevoegen, bewerken en verwijderen, ook direct vanaf de pagina van een boon. Je kunt dezelfde boon maar één keer per dag proeven.
- ➕ Nieuwe koffiebonen indienen. Een admin keurt ze eerst goed voordat ze zichtbaar worden.

**Als admin**
- ✅ Ingediende bonen goedkeuren of afwijzen
- 🗑️ Bonen toevoegen en verwijderen (de gekoppelde proefsessies worden dan ook verwijderd)
- 🧹 Proefsessies van andere gebruikers verwijderen
- 🛠️ Alles beheren via het Django-admin-paneel op `/admin/`

<p align="center">
  <img src="docs/nieuwsfeed.png" alt="Nieuwsfeed" width="49%">
  <img src="docs/bean-detail.png" alt="Detailpagina van een koffieboon" width="49%">
</p>

## Installeren en starten

Je hebt **Python 3.12 of nieuwer** nodig.

```bash
git clone https://github.com/Fedde-Pons/Coffee-bean-collector-DJANGO.git
cd Coffee-bean-collector-DJANGO
pip install -r requirements.txt

cd CoffeeTasting
python3 manage.py migrate
python3 manage.py runserver
```

Open daarna [http://127.0.0.1:8000](http://127.0.0.1:8000) in je browser.

## Demo-accounts

De meegeleverde database bevat al koffiebonen, proefsessies en een paar demo-gebruikers. Alle accounts hebben het wachtwoord **`koffie2026`**.

| Gebruikersnaam | Rol |
| --- | --- |
| `admin` | Admin: bonen goedkeuren en beheren, toegang tot `/admin/` |
| `sara_filter`, `noah_press`, `emma_aero`, `max_espresso` | Gewone gebruikers |

Wil je met een lege database beginnen? Verwijder dan `CoffeeTasting/db.sqlite3`, voer `python3 manage.py migrate` uit en maak een eigen admin aan met `python3 manage.py createsuperuser`.

## Datamodel

| Model | Velden |
| --- | --- |
| **Bean** | naam, land van herkomst, brander, oogstseizoen, leverbaar, goedgekeurd (en door wie) |
| **Tasting** | boon, gebruiker, datum, beschrijving |
| **Profile** | gebruiker, woonplaats, geboortedatum, favoriete zetmethode |

Gebruikers zelf zijn de standaard Django-`User`. Elke gebruiker heeft één `Profile`.

## Projectstructuur

```
CoffeeTasting/
├── manage.py
├── db.sqlite3              # SQLite-database met demodata
├── CoffeeTasting/          # Projectinstellingen en hoofd-URL's
└── base/                   # De app
    ├── models.py           # Bean, Profile, Tasting
    ├── views.py            # Alle pagina's en de rechten (login / admin)
    ├── forms.py            # Formulieren voor registratie, profiel, bonen en proefsessies
    ├── urls.py
    ├── templates/          # HTML-templates
    └── static/             # CSS, logo en favicon
```

## Gebouwd met

- [Django 6](https://www.djangoproject.com/)
- SQLite
- HTML-templates met eigen CSS

## Over dit project

Gemaakt door **Fedde Pons** en **Serhat** ([@srhtnl](https://github.com/srhtnl)) tijdens het keuzevak Django in jaar 1 van de opleiding Informatica aan de Hogeschool Rotterdam.

> Dit is een schoolproject en niet bedoeld om zo online te zetten: `DEBUG` staat aan en de `SECRET_KEY` staat in de code.
