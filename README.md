# Hi, I'm Neda 👋

I am a junior iOS developer in Stockholm and a career changer from accounting and business. I study in Folkuniversitetet's two-year Mobile Application Developer program (2025-2027).

I build native iOS apps with Swift and SwiftUI, and I am learning web development with React and JavaScript. I use AI development tools every day, and I review and test the code they help me write.

## My projects

| Project | Type | Built with | Features | Links |
|---|---|---|---|---|
| **Token Meter: AI Usage** | iOS, solo, **on the App Store** | Swift, SwiftUI, WidgetKit, Keychain, OAuth 2.0 | Shows AI usage quota for Claude, Codex, OpenRouter and Google Drive. Dashboard and home screen widget. Four sign-in flows. Light and dark theme. | [Code](https://github.com/Nedakhalaj/Token-Meter-AI-Usage) · [App Store](https://apps.apple.com/se/app/token-meter-ai-usage/id6827233004) |
| **DailyCheck** | iOS, solo, in development | Swift, SwiftUI, Firebase (Auth, Firestore, Cloud Functions), GitHub Actions | Daily check-in for people who live alone. One tap a day; if the deadline is missed, chosen contacts get an email. Reminder notification, anonymous sign-in, automatic data deletion. | [Code](https://github.com/Nedakhalaj/DailyCheck) |
| **Little Habits, Progress** | iOS, solo | SwiftUI, SwiftData, Swift Charts | Habit tracker with daily check-off, 7-day streak grid, charts and a focus timer. All data stays on the phone. | [Code](https://github.com/Nedakhalaj/Little-Habits-Progress-LHP-) |
| **LocalGuide** | iOS, team of four | SwiftUI, MapKit, Core Location, AVFoundation, Firebase | Create, find and share audio-guided tours on a map. Scrum, code reviews in pull requests. | [Code](https://github.com/JungblomSt/LocalGuide) |
| **FilmShelf** | React, school project | React, JavaScript, React Router, Vite, TMDb API | Browse and search movies, detail page for each film, shopping cart, loading and error states. | [Code](https://github.com/Nedakhalaj/FilmShelf) |
| **CodeQuiz Live** | Web, solo, in development | React, TypeScript, Node.js, Express, PostgreSQL, Prisma, Docker | A quiz game for practicing iOS, Android and full-stack interview questions. Built so far: quiz API with seed data, database schema, and a React client that lists quizzes. Next: live multiplayer rounds. | [Code](https://github.com/Nedakhalaj/codequiz-live) |

## More about Token Meter

An iOS app that shows how much of your AI usage quota is left across Claude, Codex, OpenRouter, and Google Drive, as progress bars on a dashboard and a home screen widget. Everything runs on the phone, with no backend. It is live on the App Store.

I built it from an empty Xcode project, one feature per branch and pull request. Working on it, I learned to:

- call real REST APIs with async/await and Codable, and map four different responses into one shared model
- build four kinds of sign-in: API key, in-app web login, OAuth 2.0 with PKCE, and OAuth device code
- keep credentials in the Keychain and share data with a WidgetKit widget through an App Group
- use typed errors, so the app offers Reconnect for a sign-in problem and Retry for a network problem
- structure the app in MVVM and write unit tests with Swift Testing

It is the iOS version of an existing Android app, [ai-usage-android](https://github.com/ateymoori/ai-usage-android) by AmirHossein Teymoori. I took the idea, the provider list, and the design from there, and wrote the iOS app myself.

## Tech I work with

- **iOS:** Swift, SwiftUI, UIKit, SwiftData, Swift Charts, MapKit, Core Location, AVFoundation, WidgetKit, Keychain
- **Web (learning):** React, JavaScript, TypeScript, React Router, HTML, CSS, Vite, Node.js, Express, PostgreSQL, Prisma, Docker
- **Data and networking:** REST APIs, URLSession, async/await, Codable, OAuth 2.0, Firebase (Authentication, Firestore, Storage, Cloud Functions)
- **Architecture and testing:** MVVM, Swift Testing, Maestro, code reviews in pull requests
- **Other languages:** Python, Kotlin, Java
- **Tools and ways of working:** Xcode, Git and GitHub, Agile, Scrum, Claude Code, GitHub Copilot

## A bit more about me

- Languages: Persian (native), English (fluent), Swedish (intermediate, improving)
- My background in finance taught me to care about details and reliable work.

## Contact

- LinkedIn: [linkedin.com/in/neda-khalaj](https://www.linkedin.com/in/neda-khalaj)
- Website: [nedakhalaj.com](https://nedakhalaj.com)
- Email: neda.khalaj7168@gmail.com
  
