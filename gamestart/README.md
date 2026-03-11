# GAME START! — PHP Site Setup Guide

## Folder Structure

```
gamestart/
├── index.php           ← Homepage (genre cards + latest games)
├── category.php        ← Genre page   (?id=1)
├── article.php         ← Game detail  (?id=1)
├── setup.sql           ← Run this FIRST to create & seed the DB
├── css/
│   └── style.css       ← All styles
├── images/
│   └── logo.png        ← Your GAME START! logo (copy it here)
└── includes/
    ├── db.php          ← PDO database connection
    ├── header.php      ← Shared <head> + <header>
    └── footer.php      ← Shared <footer> + </body>
```

---

## Step 1 — Copy to XAMPP

Paste the entire `gamestart/` folder into:
```
C:\xampp\htdocs\gamestart\
```

---

## Step 2 — Add the logo

Copy your `logo.png` file to:
```
C:\xampp\htdocs\gamestart\images\logo.png
```

---

## Step 3 — Create the database

1. Start **Apache** and **MySQL** in the XAMPP Control Panel
2. Open your browser and go to: `http://localhost/phpmyadmin`
3. Click **Import** in the top menu
4. Choose `setup.sql` from this folder
5. Click **Go**

This will create the `gamestart` database with all 4 genres and 24 games.

---

## Step 4 — Check db.php credentials

Open `includes/db.php` and confirm:
```php
$host   = 'localhost';
$dbname = 'gamestart';
$user   = 'root';
$pass   = '';          // empty by default in XAMPP
```

---

## Step 5 — Open in browser

```
http://localhost/gamestart/
```

---

## Adding Real Game Images (Optional)

When you have game screenshots, name them:
```
game-01.jpg  → League of Legends
game-02.jpg  → Dota 2
game-03.jpg  → Mobile Legends
...
game-24.jpg  → Baldur's Gate 3
```

Place them in `images/` then in `index.php`, `category.php`, and `article.php`
uncomment the `<img>` tag and comment out the placeholder `<div>`.

---

## Page URLs

| Page         | URL                                  |
|--------------|--------------------------------------|
| Home         | `http://localhost/gamestart/`        |
| MOBA genre   | `http://localhost/gamestart/category.php?id=1` |
| FPS genre    | `http://localhost/gamestart/category.php?id=2` |
| Strategy     | `http://localhost/gamestart/category.php?id=3` |
| Adventure    | `http://localhost/gamestart/category.php?id=4` |
| Any article  | `http://localhost/gamestart/article.php?id=1`  |
