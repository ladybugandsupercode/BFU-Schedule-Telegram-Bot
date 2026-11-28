# 🎓 BFU Schedule Bot

> **[🤖 Try the bot in Telegram](https://t.me/bfu_schedule_super_bot)**

A Telegram bot providing instant access to up-to-date class schedules for students of BFU Im. Kant. This project was created as a direct response to the inconvenience of the official website: no ads, one-second navigation, and data always at your fingertips in your favorite messenger.

## ✨ Why Students Choose This Bot

-   **Speed.** Schedules load in 0.3 seconds with no page reloads or CAPTCHAs.
-   **Accuracy.** Full teacher names, lesson numbers, classrooms, and subgroup details—all in a single message.
-   **Reliability.** Official university API integration + multi-level caching. Even if the BFU server is down, the bot displays the last saved data with an honest warning.
-   **Comfort.** Bilingual interface (🇷🇺/🇬🇧), adaptive menu, and support for any date: today, tomorrow, this week, or any custom day in the past or future.
-   **Free Forever.** No subscriptions, hidden fees, or request limits.

## 🛠 Tech Stack

The project is built on a modern stack ensuring stability and scalability:

-   **Aiogram 3.x** — asynchronous handling of thousands of concurrent requests
-   **curl_cffi** — bypassing protection mechanisms and mimicking browser traffic for stable API interaction
-   **SQLite + Persistent Storage** — reliable storage of user settings and schedule cache
-   **Railway** — cloud hosting with auto-scaling and monitoring

## 💡 Development History

The bot started as a personal tool for classmates' convenience. Within its first month, it grew into a full-fledged service:

1.  Received an official API token from the BFU IT Department for stable data access
2.  Implemented graceful degradation — the bot doesn't crash during outages but continues operating on cached data
3.  Added English language support for international students
4.  Deployed multi-level caching, reducing load on the university server by 80%
5.  Created an admin notification system for real-time user updates

## 🤝 University Collaboration

The project develops through ongoing dialogue with the BFU IT Department. Regular feedback exchange helps improve data quality and resolve technical issues promptly. This makes the bot not just a third-party tool, but part of the university's digital student support ecosystem.

---

*Made with ❤️ by a BFU student for BFU students*
