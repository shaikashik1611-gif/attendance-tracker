# Student Attendance Tracker

A clean, responsive, zero-dependency web application to track subject-wise attendance, monitor overall progress, and stay above the **75% minimum attendance requirement**. Built with vanilla HTML, CSS, and JavaScript with automatic `localStorage` persistence.

---

## ✨ Features

- **Dashboard Summary:**
  - Displays **Overall Attendance Percentage** and total attended/held ratio across all subjects.
  - Shows **Total Subjects Tracked** and the count of subjects **Below 75% Requirement**.
- **Full CRUD Functionality:**
  - **Create:** Add new subjects with Subject Name, Subject Code, Total Classes Held, and Classes Attended (with validation ensuring `Attended <= Total` and non-negative whole numbers).
  - **Read, Search & Filter:** View subjects in responsive cards featuring a visual progress bar (with a 75% threshold marker), attendance percentage, and color-coded status badges (`Safe ≥ 75%` in green, `Shortage < 75%` in red). Filter by **All**, **Safe**, or **Shortage** tabs, or search live by subject name/code.
  - **Update & Quick Mark:** Instantly log attendance with **`+ Attended`** and **`+ Missed`** buttons directly on each card, or open the **Edit** modal to modify any subject's details.
  - **Delete:** Remove subjects safely via a confirmation modal.
- **Smart Attendance Insights:**
  - Automatically calculates how many upcoming classes you can safely miss while staying ≥ 75%, or how many consecutive classes you need to attend to recover from a shortage.
- **Persistent Storage & Demo Data:**
  - Saves all updates automatically to browser `localStorage`.
  - Pre-populates 3 sample subjects on first visit (`Discrete Mathematics: 26/30`, `Data Structures: 18/26`, `Database Management Systems: 22/25`).
  - Includes a **Reset Demo Data** button to restore the sample data anytime.
- **Responsive & Accessible UI:**
  - Works seamlessly across desktop, tablet, and mobile screens.
  - Supports keyboard `Esc` key to close modals and displays toast notifications for user actions.

---

## 🚀 Getting Started

No build tools, package managers, or backend server are required.

1. Download or copy the application code into a file named `index.html`.
2. Double-click `index.html` (or open it directly in any modern web browser such as Chrome, Firefox, Edge, or Safari).
3. Start tracking your attendance!

---

## 🛠️ Tech Stack

- **HTML5** – Semantic markup and accessible modal/form controls
- **CSS3** – Custom properties, CSS Grid, Flexbox, and responsive media queries
- **JavaScript (ES6+)** – DOM manipulation, validation, attendance calculations, and `localStorage` persistence

---

## 📊 Attendance Calculation Logic

- **Subject Percentage:** `(Classes Attended / Total Classes Held) × 100`
- **Safe Buffer (when ≥ 75%):** Calculates the maximum number of classes you can miss while keeping your percentage at or above 75%.
- **Recovery Target (when < 75%):** Calculates the minimum consecutive classes you must attend to reach the 75% threshold.

---

## 📁 Project Structure

```text
├── index.html   # Complete self-contained application (HTML, CSS, and JS)
└── README.md    # Project documentation
