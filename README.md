# Smart School Management System

**Krishna Parekh, MCA**

A one-page demo app for a small school. It works in Gujarati and English.

**[Open the live demo](https://krishu1234512345-alt.github.io/school-management/)**

![Dashboard with counts for students, teachers, attendance, fees and exams](images/dashboard.png)

## What is this project?

Think of a school office with five notebooks: students, teachers, attendance, fees and exams. This app puts all five on one screen.

## Features

| Part | What it does |
|---|---|
| Dashboard | Counts the records in each part |
| Students and Teachers | Saves names, class or subject, and phone |
| Attendance | Marks present or absent for a date |
| Fees | Works out how much is still due |
| Exams | Shows pass or fail from the marks (33 or more is a pass) |
| Language button | Switches between Gujarati and English |

![Fees page showing total, paid and due](images/fees.png)

## Languages used

HTML, CSS and JavaScript in one file. Records are kept in the browser with `localStorage`.

## Run it on your laptop

1. Press the green **Code** button, then **Download ZIP**. Unzip it.
2. Double click `index.html`.

## Use case

A small school or tuition class can use it to see how a digital register would work, before paying for a full system.

## How the code works
1. **HTML** gives the page three parts: header, menu (`nav`) and content (`main`).
2. **CSS** (`<style>`) sets colours and layout. `grid` makes the form fit phones and computers.
3. **Language:** each label is `[Gujarati, English]`; `t()` picks one.
4. **Modules:** the object `M` lists the fields of each section. Add a line there to add a new box.
5. **Storage:** `localStorage` keeps records in this browser.
6. **`field()`** builds an input box or dropdown.
7. **`render()`** draws the menu, then the dashboard or a form and table.
8. **Save/Delete:** change the data, save it, draw again.

## Demo only
There is no login or server. Data stays in one browser and is not shared. Do not enter real student details.
