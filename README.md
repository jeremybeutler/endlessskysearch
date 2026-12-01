# Endless Sky Ship Search

**A relational database and web app for exploring and customizing ship data from the
open-source game *Endless Sky*.** Users search ships by attributes, weapons and default
outfits, and create or modify their own custom ships, while the base-game data stays
protected from edits.

`PostgreSQL` · `SQL` · `Python` · `Flask` · `Jinja` · `HTML/CSS`

Team project (IT&C 350, Database Design) with Facundo Fernandez and Ethan Richmond.

---

## What this project demonstrates

- **Data modeling:** a normalized PostgreSQL schema for ships, outfits and their many
  attributes, with constraints that enforce business rules such as read-only base-game ships.
- **Data ingestion:** a Python converter that turns the game's own data files into SQL inserts.
- **Querying:** views and aggregate queries that assemble a complete ship profile from many tables.
- **Full CRUD web app:** search, view, create and update flows built on Flask and SQL.

My contributions focused on the web app's create, update, search and view features and
the SQL init and insert scripts.

## Project layout

```
data/scripts/   init.sql (schema), insert.sql, view.sql, delete.sql, txt_to_sql-insert.py
web/            Flask app (main.py), templates, static CSS
```

## Run it locally

Requires PostgreSQL 14+ and Python 3.

```sh
cd data/scripts
sudo -u postgres psql -f init.sql
sudo -u postgres psql -f insert.sql

cd ../../web
cp .env.example .env          # fill in your database connection
pip install -r requirements.txt
python main.py
```

A quick reference for common `psql` commands is in [data/psql_help.txt](data/psql_help.txt).
