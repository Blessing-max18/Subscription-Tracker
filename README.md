# Track MySub

A lightweight, cloud-connected personal subscription tracker built with **HTML**, **CSS**, **JavaScript**, and **Supabase (PostgreSQL)**. It helps track recurring monthly and yearly expenses, upcoming renewal dates, and total annual spending from any device.

## Live Demo
[View Live App on GitHub Pages](http://Blessing-max18.github.io/Subcription-Tracker/)


## Features
* **Real-Time Cloud Sync:** Powered by a live PostgreSQL SQL database via Supabase.
* **Automatic Spend Calculations:** Instantly calculates total monthly spend, yearly estimates, and active plan counts.
* **CRUD Operations:** Add new subscriptions (`INSERT`), view upcoming renewals sorted by date (`SELECT`), and remove canceled plans (`DELETE`).
* **Zero Build Tools Required:** Built with vanilla HTML, CSS, and browser `fetch()` APIs—runs directly on GitHub Pages.


## Tech Stack
* **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+ `fetch` API)
* **Database & Backend:** Supabase (PostgreSQL + REST API)
* **Hosting:** GitHub Pages


## Database Schema (SQL)
To replicate the database table in Supabase, run the following SQL query in the **SQL Editor**:

sql
CREATE TABLE subscriptions (
  id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name TEXT NOT NULL,
  cost NUMERIC NOT NULL,
  cycle TEXT NOT NULL,
  renewal_date DATE NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);


## How to Run Locally
1. Clone or download this repository.
2. Open `index.html` and replace `SUPABASE_URL` and `SUPABASE_KEY` with your own Supabase project credentials.
3. Open `index.html` in any web browser or deploy the repository using **GitHub Pages**.


## Future Improvements
* [ ] User authentication (Sign Up / Login) with Row Level Security (RLS)
* [ ] Edit existing subscriptions (`UPDATE` queries)
* [ ] Visual countdown badges for bills due within 7 days
