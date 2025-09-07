# World Visited Countries

This is a simple Node.js and Express project with PostgreSQL and EJS.
It allows users to enter a country name, looks up its country code in the database, and keeps track of the countries that have been "visited".
The visited countries are stored in a PostgreSQL table and displayed on a web page.

## Features

- Enter a country name in a text field
- Looks up the country code from the `countries` table
- Stores the visited country in the `visited_countries` table
- Prevents duplicate entries if a country has already been visited
- Displays the list of visited countries and a total count
- Error messages shown in the input placeholder:
  - "Country not found, try again!"
  - "Country already been visited, try again!"

## Requirements

- Node.js
- PostgreSQL
- npm (comes with Node.js)

## Setup

1. Clone this repository or copy the project files.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file in the project root:
   ```bash
   DB_USER=your_postgres_user
   DB_HOST=localhost
   DB_NAME=your_database_name
   DB_PASS=your_password
   DB_PORT=5432
   ```
4. Set up the database tables:

   ```sql
   CREATE TABLE countries (
     id SERIAL PRIMARY KEY,
     country_name VARCHAR(100) NOT NULL,
     country_code VARCHAR(5) NOT NULL UNIQUE
   );

   CREATE TABLE visited_countries (
     id SERIAL PRIMARY KEY,
     country_code VARCHAR(5) NOT NULL UNIQUE
   );
   ```

5. Import data for `countries` and `visited_countries` from csv folder
6. Start the server
   ```bash
   npm install
   ```
7. Open in your browser
   ```
   http://localhost:3000
   ```
