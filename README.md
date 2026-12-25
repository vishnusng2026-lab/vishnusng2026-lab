# Vishnu Vardhan Singh

Business analyst in Hyderabad. I take a process that lives in someone's head, write down what it actually does, and build the version that doesn't need them to remember it.

Currently finishing a BBA, and freelancing in business analysis since 2022.

### What I do

Most of the work looks the same from the outside. A team rebuilds the same report by hand every Monday. A workflow depends on one person who is on leave next week. A spreadsheet has grown three years past what anyone can explain.

I map it, write the requirement down so it survives the next person, then build the small thing that replaces the manual step: a sheet that cleans its own input, a dashboard that answers one question properly, or a short document that stops the same conversation happening every fortnight.

### Laksh: reminders that call you

[Web prototype](https://github.com/vishnusng2026-lab/laksh) / [Android app](https://github.com/vishnusng2026-lab/laksh-android)

Reminders get swiped away. A phone call doesn't. Laksh rings at the time you set, with a full-screen incoming-call screen over the lock screen, plays a voice note you recorded or reads the task aloud, then waits for you to mark it done or snooze it. Miss the call and it rings again five minutes later.

I built it twice to find out where each platform breaks, in React and TypeScript for the browser and in Kotlin for Android. The Android build was the real problem. A timer that only runs while the app is open is useless, so it schedules a system alarm with `setAlarmClock`, checks whether you are already on a real call before interrupting, and puts every alarm back after a reboot. Nothing leaves the phone: the app has no internet permission.

### Tools

Excel and Google Sheets are where I am fastest, from pivot tables and data validation to cleaning up exports nobody built for reuse. SQL and Power BI are the next ones up, good enough to query and build a report, and getting better. Figma for wireframes. React and TypeScript when a prototype has to be clickable rather than described.

### How I work

Write the requirement down before building anything. If it cannot be written down, it is not clear yet. Show the draft early, while it is still cheap to change. Say what changed, not what was done.

Most of my client work stays with the client, so the public repos here are what I can show. If you want to talk about a role, a message here reaches me.

---

Hyderabad, India. Open to business analyst and MIS roles.
