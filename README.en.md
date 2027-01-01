# Water Reminder

[Português](README.md) · **English**

A web app that helps you keep up the habit of drinking water: it logs each drink, calculates the next reminder and counts the consecutive days on target. It was created to learn back-end development with PHP.

![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)
![Bootstrap 5.3](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)

> **Status:** study project, not recommended for production. Automatic login stores a hash in a cookie, which is not safe in real applications.

## Features

- User sign-up, login and profile
- Log of the time of the last drink
- Next reminder calculated from the chosen interval
- Count of consecutive days on target
- Layout adapted to mobile and desktop

## Tech stack

| Layer | Choice |
|---|---|
| Back end | PHP, organized in classes |
| Interface | HTML and Bootstrap |
| Data | `db/db.json` file |

## Getting started

```bash
git clone https://github.com/maria-brito15/water-reminder-php.git
cd water-reminder-php
```

```bash
php -S localhost:8000
```

Open `http://localhost:8000/pages/index.php`. PHP needs write permission on `db/db.json`.

## Project structure

```
pages/      # pages: home, login, sign-up, dashboard, profile and logout
php/        # classes for login, sign-up, user, streak and data
includes/   # header and footer
db/         # JSON data
prints/     # screenshots
```

## Screens

**Home page**

<p align="center">
  <img src="prints/inicio_desktop.png" alt="Home page (desktop)" height="300" />
  <img src="prints/inicio_mobile.png" alt="Home page (mobile)" height="300" />
</p>

**Dashboard**

<p align="center">
  <img src="prints/dashboard_desktop.png" alt="Dashboard (desktop)" height="300" />
  <img src="prints/dashboard_mobile.png" alt="Dashboard (mobile)" height="300" />
</p>

**Profile**

<p align="center">
  <img src="prints/perfil_desktop.png" alt="Profile (desktop)" height="300" />
  <img src="prints/perfil_mobile.png" alt="Profile (mobile)" height="300" />
</p>

**Sign-up**

<p align="center">
  <img src="prints/registro_desktop.png" alt="Sign-up (desktop)" height="300" />
  <img src="prints/registro_mobile.png" alt="Sign-up (mobile)" height="300" />
</p>

**Login**

<p align="center">
  <img src="prints/login_desktop.png" alt="Login (desktop)" height="300" />
  <img src="prints/login_mobile.png" alt="Login (mobile)" height="300" />
</p>

---

Developed by [Duda P. Brito](https://dudabrito.netlify.app/)

If this project helped you, [buy me a coffee on Ko-fi](https://ko-fi.com/dudapbrt) ☕
