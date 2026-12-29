# Koottu — Campus Peer Mentorship Platform

**Koottu** is a mobile-first Progressive Web App (PWA) that connects college juniors with senior student mentors inside the same campus. Built with zero-dependency Vanilla JavaScript, HTML5/CSS3, and **Supabase** (PostgreSQL + Realtime WebSockets + Storage).

## Features
- **Campus-exclusive matching:** Discover mentors filtered by college, branch, skills, and live slot availability.
- **Smart match scoring:** Calculates compatibility from shared skills and academic branch, sorting the deck by best fit.
- **Live capacity tracking:** Hides mentors who have reached their max mentee limit and displays remaining slots.
- **Two-way real-time chat:** Powered by Supabase Realtime WebSockets with message deduplication and offline pending queue.
- **Mentor & Junior dashboards:**
  - Mentors can publish/edit profiles, manage active mentees, preview their swipe card, and end mentorships.
  - Juniors can manage their profile, crop & upload avatars (HTML5 Canvas), view their matched mentor, and switch after a 1-week trial.
- **In-app feedback & issue tracker:** Rate the experience (1–5 stars), suggest improvements, or report bugs with submission history.
- **Offline-ready PWA:** Network-first service worker for automatic updates with cached offline fallback.

## Tech Stack
- **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+), HTML5 Canvas API
- **Backend / Cloud:** Supabase (PostgreSQL, Realtime, Auth, Storage)
- **PWA:** Web App Manifest + Service Worker (`sw.js`)

## Local Setup
1. Clone this repository:
   ```bash
   git clone https://github.com/Jyothikrishna06/Kootu.git
   ```
2. Follow [KOOTU-setup-guide.md](./KOOTU-setup-guide.md) to create your Supabase tables, Realtime publication, and Storage bucket.
3. Update `SUPABASE_URL` and `SUPABASE_KEY` in `script.js`.
4. Open `index.html` using a local server (e.g., VS Code Live Server or `npx serve .`).

## License
MIT
