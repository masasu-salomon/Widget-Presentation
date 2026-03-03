# Widget Presentation — Submission Checklist

Do these **before 5:00 PM** on the day you presented.

---

## 1. Screenshot

- [ ] You have a file named **`screenshot.png`** in the project root (same folder as README.md).
- [ ] It shows your app’s final UI (e.g. profile screen with the card expanded or collapsed).
- [ ] README already embeds it with `![Profile screen](screenshot.png)`.

---

## 2. README

- [x] **One-line widget description** — Done in README (AnimatedContainer profile card demo).
- [x] **Run instructions** — Done (`flutter pub get` and `flutter run`).
- [x] **Short note on the three attributes** — Done (duration, curve, padding).
- [x] **Screenshot embedded** — Done (replace with your file if you use a different name).
- [ ] **Presentation date** — In README, replace the placeholder with the actual date you presented (e.g. *March 2, 2025*).
- [ ] **Your own words** — Assignment says a README written mostly by AI can earn zero. Add or edit a sentence or two in your own words (e.g. what you built or what you found useful about AnimatedContainer).

---

## 3. Meaningful commits (required by rubric)

Avoid a single “final” commit. Push at least 2–3 commits with clear messages, for example:

```bash
# If the repo is new and empty:
git add .
git commit -m "Add Flutter profile screen with AnimatedContainer demo"
git add README.md
git commit -m "Add README: run instructions, three attributes, screenshot"
# If you already did 'git add README.md' and 'first commit', add the rest:
git add .
git commit -m "Add profile app and README with widget description and attributes"
git push -u origin main
```

Or split further, e.g. one commit for app code, one for README.

---

## 4. Push and submit

- [ ] Repo is **public**: https://github.com/masasu-salomon/Widget-Presentation
- [ ] Push: `git push -u origin main` (or your branch).
- [ ] Submit the **repo URL** in Canvas (text entry or website URL).
- [ ] In the **comment** field, add the **date of your in-class presentation** so the grader can confirm.

---

## Rubric quick check

| Criterion | What’s in the repo |
|-----------|--------------------|
| Demo & real-world fit | Profile screen with tap-to-expand card |
| Code & explanation | Clean `lib/main.dart`, you presented it in class |
| Three attributes | duration, curve, padding — in README and in code |
| GitHub & submission | Public repo, README (run + attributes + screenshot), meaningful commits, link + date in Canvas before 5 PM |
