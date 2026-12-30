# ClimateWins 🌱

A web platform for sharing local climate success stories. Logged-in users can browse stories on a world map, search them, save and discuss them, and submit their own.

## Features

- Registration-based login with hashed passwords (`password_verify`)
- Story cards with a detail popup, and search by title or category
- Interactive map (Leaflet), with locations geocoded through Nominatim
- Likes, comments, "Watch Later" and recently viewed history
- Story submission with image upload (JPG, PNG or WebP, up to 2 MB)
- Admin dashboard to delete stories and users
- Air quality widget powered by OpenAQ

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | PHP 7+ (`mysqli`, `fileinfo`) |
| Database | MySQL / MariaDB |
| Frontend | HTML, CSS, vanilla JavaScript |
| Libraries | Leaflet 1.9.4, Lucide Icons |
| External services | Nominatim, CARTO map tiles, OpenAQ |
| Local server | XAMPP |

## Project Structure

```
climatewins/
├── index.php            # Map, search and story list
├── login.php
├── logout.php
├── register.php         # Required, see "Missing files"
├── profile.php          # Watch Later and history
├── submit.php           # Story submission form
├── admin.php            # Admin dashboard
├── schema.sql           # Database schema and sample data
├── includes/
│   ├── db.php           # Database connection
│   ├── header.php       # Session check and navigation
│   └── footer.php
├── api/
│   ├── interact.php     # Views, likes, watch later, comments
│   ├── save_story.php   # Saves submissions and images
│   ├── migrate.php      # Creates the user and interaction tables
│   └── aqi_proxy.php    # Required, see "Missing files"
└── assets/
    ├── css/styles.css
    ├── js/main.js
    └── uploads/         # Created automatically
```

## Setup

1. Install [XAMPP](https://www.apachefriends.org/) and start **Apache** and **MySQL**.
2. Copy the project into `htdocs/climatewins/`, using the structure above.
3. Import `schema.sql` through phpMyAdmin (`http://localhost/phpmyadmin`). Import it only once, because re-importing duplicates the sample stories.
4. Add the admin column. The code needs it, but `schema.sql` does not create it:

   ```sql
   USE climate_wins;
   ALTER TABLE users ADD COLUMN is_admin TINYINT(1) NOT NULL DEFAULT 0;
   ```

5. Check the database credentials in `includes/db.php`. The defaults are `root` with an empty password, for local development only.
6. Open `http://localhost/climatewins/`.

### Creating an admin

Register an account, then run:

```sql
UPDATE users SET is_admin = 1 WHERE username = 'your_username';
```

Log out and back in for the change to apply.

## Missing Files

The code refers to two files that are not included in this set:

- **`register.php`**: linked from the login page. Without it, create a user manually. Generate a password hash:

  ```bash
  php -r "echo password_hash('your_password', PASSWORD_DEFAULT);"
  ```

  Then insert it:

  ```sql
  INSERT INTO users (username, password) VALUES ('your_username', 'paste_hash_here');
  ```

- **`api/aqi_proxy.php`**: called by `main.js` for the air quality widget. It should return OpenAQ v3 data as JSON (OpenAQ v3 needs an API key). Without it, the widget shows "temporarily disconnected".

## Known Security Issues

This project is for learning and local use. Fix these before deploying it:

- [ ] **Stored XSS:** `main.js` inserts comments, usernames and story fields into the page with `innerHTML`. Use `textContent` or escape the values.
- [ ] **Unauthenticated uploads:** `api/save_story.php` does not check for a logged-in session.
- [ ] **No CSRF protection** on forms or API actions, including admin deletes.
- [ ] **Exposed migration script:** anyone can run `api/migrate.php`. Remove it or restrict access.
- [ ] **Session fixation:** call `session_regenerate_id(true)` after login.
- [ ] **Leaked error details:** `interact.php` returns exception messages to the client.
- [ ] **Stale sessions and orphaned data:** deleted users stay logged in until their session ends, and there are no foreign keys to clean up their records.
- [ ] **Default database credentials:** use a dedicated, limited-privilege MySQL user.

## Troubleshooting

| Problem | Likely cause |
|---|---|
| `Unknown column 'is_admin'` | Setup step 4 was skipped |
| "Headers already sent" on login | Enable `output_buffering` in `php.ini` |
| Map markers appear slowly | Expected: requests are spaced 1.2 s apart for Nominatim |
