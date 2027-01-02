<!-- Edit this file in the private repository (docs/public-readme/az). Every hourly publish replaces everything here, so a change made on GitHub is lost. -->

# JobRadar AZ

A job search website and Telegram bot for Azerbaijan. I built it and I run it.

**Website:** [jobradaraz.com](https://jobradaraz.com/en/) · **Telegram bot:** [@JobRadarAzBot](https://t.me/JobRadarAzBot)

![Vacancies on JobRadar AZ, 27 December 2026](vacancies.jpg)

> The files in this repository are the finished website. A program writes them again every hour. The bot and the data pipeline (scrapers, matching, AI checks, employer portal, tests) live in a private repository.

## The problem

Vacancies in Azerbaijan are spread over many job sites and Telegram groups. People check them one by one, see the same post again and again, and can still miss the job that fits them.

## What it does

- Puts vacancies from 38 job sites and Telegram groups in one place and updates the website every hour
- Sends each person the jobs that fit, on Telegram
- Shows salaries by profession, counted from the posts that state the pay
- Lets employers post a vacancy for free; every post is checked before it goes live
- Works in Azerbaijani, Russian and English

## How it works

1. **Collect.** Python scrapers read the job sites, and Telethon reads the Telegram groups.
2. **Clean.** The same vacancy from several places becomes one. Old posts and posts that are not vacancies are removed.
3. **Match.** Each user chooses a field and a city once. Keyword rules find the posts, then an LLM reads each one, and only the posts it confirms are sent. The LLM sees the user's choices, never the name.
4. **Publish.** The website is built as static pages and goes to GitHub Pages every hour.

## Numbers (27 December 2026)

- 4,600+ open vacancies
- 38 job sites, plus Telegram groups
- 1,300+ posts with a stated salary, used for the salary page
- 380+ people have joined the bot
- 4,300+ automated tests

![Salaries by profession, 27 December 2026](salaries.jpg)

## Stack

Python, Flask, Telethon, web scraping, LLM APIs (Groq, Gemini), PostgreSQL (Supabase), GitHub Pages, Cloudflare

## More

- JobRadar Dubai, the second version, for Dubai and the UAE: [website](https://jobradardubai.com), [repository](https://github.com/nabiyevsamir-002/JobRadar-Dubai-Site)
- My other projects: [github.com/nabiyevsamir-002](https://github.com/nabiyevsamir-002)
