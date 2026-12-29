# Smart School Management System (Bhavnagar)
One-page demo app: student registration, teachers, attendance, fees and exams. Gujarati and English. No installation needed: open `index.html` in a browser.

## How the code works
1. **HTML** gives the page three parts: header, menu (`nav`) and content (`main`).
2. **CSS** (`<style>`) sets colours and layout. `grid` makes the form fit phones and computers.
3. **Language:** each label is `[Gujarati, English]`; `t()` picks one.
4. **Modules:** the object `M` lists the fields of each section. Add a line there to add a new box.
5. **Storage:** `localStorage` keeps records in this browser.
6. **`field()`** builds an input box or dropdown.
7. **`render()`** draws the menu, then the dashboard or a form and table.
8. **Save/Delete:** change the data, save it, draw again.

## Publish with GitHub
1. Sign in at github.com and create a **public** repository named `school-management`.
2. Choose **Add file > Upload files**, add `index.html` and `README.md`, then **Commit changes**.
3. Go to **Settings > Pages**, select **Deploy from a branch**, then `main` and `/ (root)`, and **Save**.
4. After a few minutes the site is at `https://YOUR-USERNAME.github.io/school-management/`.

## Demo only
There is no login or server. Data stays in one browser and is not shared. Do not enter real student details.
