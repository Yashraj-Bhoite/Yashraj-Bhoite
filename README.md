<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/hero-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/hero-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" alt="Yashraj Bhoite, Data Scientist at Deye Inverter Technology" width="100%">
</picture>

I'm a data scientist at Deye Inverter Technology. I collect operations data, clean it, analyse it, and build the tools people use to act on it. I'm currently going deeper into data engineering.

<a href="https://yashraj-bhoite.github.io"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/portfolio-dark.svg"><img src="assets/portfolio-light.svg" alt="Portfolio" height="42"></picture></a> <a href="https://www.linkedin.com/in/yashraj-bhoite-524b42263"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/linkedin-dark.svg"><img src="assets/linkedin-light.svg" alt="LinkedIn" height="42"></picture></a> <a href="mailto:yashrajyb000@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/email-dark.svg"><img src="assets/email-light.svg" alt="Email" height="42"></picture></a>

## How I work with data

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/flow-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/flow-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/flow-dark.svg">
  <img src="assets/flow-light.svg" alt="Collect: REST APIs, WhatsApp, IVR, Google Sheets. Move: Python, APScheduler, AWS Lambda. Store: PostgreSQL, MySQL, SQLite, Amazon S3. Analyse: pandas, NumPy, scikit-learn. Ship: Django, Next.js, React, Docker." width="100%">
</picture>

## Selected work

<details open>
<summary><b>Deye India Operations Portal</b>: complaints, stock, logistics and attendance in one place</summary>

Replaces spreadsheets and phone calls with tracked workflows.

- CRM for dealer and customer complaints, with IVR and WhatsApp intake
- Logistics bookings, stock inward and outward forms, and attendance
- Dockerised, with smoke tests that run before each deploy

`Python` `Django` `SQLite` `Docker` `Railway`

</details>

<details>
<summary><b>Data automations</b>: scheduled jobs that collect, archive and back up</summary>

Three jobs that run on their own schedule.

| Job | What it does | Built with |
| :-- | :-- | :-- |
| Complaint puller | Collects complaint data from an API every two hours and files it in a database | Python, APScheduler, SQLite |
| Call log archive | Saves call logs to S3 every 30 minutes | AWS Lambda, SAM, EventBridge |
| Sheets backup | Backs up important Google Sheets on a schedule and logs every run | Python |

</details>

<details>
<summary><b>Ultron</b>: a voice assistant for PC and Android</summary>

My version of [Open Ultron](https://github.com/codeWithNitish01/OpenUltron), which is built on Stanford's [OpenJarvis](https://github.com/open-jarvis/OpenJarvis). I've been working on the Android side: voice ID, live voice mode, call handling by voice and location answers.

`Python` `Kotlin` `TypeScript`

[See the code](https://github.com/Yashraj-Bhoite/Ultron)

</details>

More projects are on [my portfolio](https://yashraj-bhoite.github.io).
