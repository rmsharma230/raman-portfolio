# Prompt: Interactive Personal Portfolio / Resume Website

Copy the prompt below into Claude, paste your resume where it says so, and you'll get a complete single-file website.

---

You are a senior front-end developer and designer. Build a **single-file personal portfolio / resume website** (one `index.html` with inline CSS and JavaScript, no frameworks, no build step) from the resume I paste below.

**Sections, in order:**
1. Fixed navbar with my name as the logo, section links, a 3-theme switcher and a mobile hamburger menu.
2. Full-height hero with:
   - my name, part of it in a gradient
   - a typing effect that cycles through my job titles
   - a one-line value statement
   - 3 buttons: Contact, Download resume (PDF), View work
   - 4 animated stat counters taken from real numbers in my resume
3. About: 2–3 short paragraphs, a row of client or company "pills", and cards for each role I play.
4. Skills: tabs by skill category. Clicking a tab animates in that category's skills as chips. **Do not invent skill percentages.**
5. Experience: a vertical timeline. Each role is an accordion card (title, company, dates, bullet points). The latest role starts open.
6. Projects: 6 cards with a client/category label, a title, a 2-line description and tech tags. Add filter tabs (All + each category).
7. Education and certifications: two side-by-side cards.
8. Contact: my email, website and city, plus a form that opens the visitor's email app (mailto) with the message filled in.
9. Footer with the current year.

**Interactivity:**
- **Themes:** 3 themes using CSS variables on `<html data-theme>`, saved in localStorage inside try/catch: "Midnight" (dark navy + cyan), "Clean" (white + navy), "Sunset" (dark warm + orange/pink).
- **Animations:**
  - reveal-on-scroll with IntersectionObserver
  - count-up stats
  - active nav link on scroll
  - back-to-top button
  - a toast notification helper
- **Download resume:** expand every timeline item, then call `window.print()`. Add a print stylesheet that hides the nav, buttons and form and prints on white.
- **Accessibility:** respect `prefers-reduced-motion`.
- **Responsive:** 4 → 2 stat columns, 3 → 2 → 1 project columns, and a hamburger menu under 720px.

**Code structure:** keep all content in JS constants at the top of the script (`ROLES`, `SKILLS`, `EXPERIENCE`, `PROJECTS`) so the site is easy to edit.

**Design:**
- Inter for text, JetBrains Mono for small labels.
- Generous spacing, rounded cards, subtle borders, hover lift on cards.
- A soft radial glow behind the hero.

Use only facts from my resume. Don't make up numbers, employers or achievements. Leave out my phone number.

**My resume:**
[PASTE RESUME HERE]
