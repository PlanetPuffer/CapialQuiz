# Capital City Quiz

A web quiz that shows a country and its flag and asks you to name the capital.

## What it does

- Picks a random country from a Postgres table and shows its name and flag emoji.
- Checks your answer, ignoring case and surrounding spaces, and adds to your score when correct.
- Ends the game on the first wrong answer with an alert showing the correct capital and your final score, then offers a restart.

## Tech stack

- Node.js (ES modules) and Express
- PostgreSQL via `pg`
- EJS templates, plain CSS
- `dotenv` for configuration

## Running it

Requires Node.js and a running PostgreSQL server.

1. Install dependencies:

   ```
   npm install
   ```

2. Create a database named `world` with two tables and load the CSV files from this repo. The DDL below is a minimal schema matching the CSV headers:

   ```sql
   CREATE TABLE capitals (id INT PRIMARY KEY, country TEXT, capital TEXT);
   CREATE TABLE flags (id INT PRIMARY KEY, name TEXT, flag TEXT);
   ```

   ```
   \copy capitals FROM 'capitals.csv' CSV HEADER
   \copy flags FROM 'flags.csv' CSV HEADER
   ```

   `index.js` pairs the `capitals` and `flags` rows by array index, so the two CSVs must stay in the same row order.

3. Configure the connection:

   ```
   cp .env.example .env
   ```

   Then edit `.env`:

   | Variable | Purpose |
   |---|---|
   | `PGHOST` | Postgres host |
   | `PGPORT` | Postgres port |
   | `PGUSER` | Postgres user |
   | `PGPASSWORD` | Postgres password |
   | `PGDATABASE` | Database name (`world`) |

   `.env` is gitignored.

4. Start the server:

   ```
   node index.js
   ```

   Open http://localhost:3000.

## Project structure

```
index.js        Express server, Postgres loading, quiz logic
views/          EJS template
public/         stylesheet and background image
capitals.csv    country and capital data
flags.csv       country and flag emoji data
```
