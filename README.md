# 💰 Personal Finance Tracker

A simple and responsive web application designed to help users manage their personal finances by tracking income, expenses, and overall account balance.

The Personal Finance Tracker provides a centralized dashboard where users can add, edit, delete, and filter transactions, monitor their financial activity, and visualize spending patterns through interactive charts.

## ✨ Features

- **Dashboard Overview:** Displays total balance, total income, total expenses, and transaction count.
- **Income & Expense Management:** Add transactions and classify them as income or expenses.
- **Transaction Categories:** Organize transactions into categories such as Food, Transport, Shopping, Bills, Entertainment, Health, Education, Salary, and Other.
- **Edit Transactions:** Update existing transaction details.
- **Delete Transactions:** Remove individual transactions.
- **Clear All Transactions:** Delete all stored transactions with confirmation.
- **Category & Type Filters:** Filter transactions by category and income or expense type.
- **Spending Visualization:** View expense distribution through a doughnut chart using Chart.js.
- **Local Storage:** Automatically save transaction data in the browser so it remains available after refreshing the page.
- **Dark Mode:** Switch between light and dark themes.
- **Responsive Design:** Adaptable layout for desktop, tablet, and mobile screens.
- **Input Validation:** Prevent empty descriptions and invalid or non-positive transaction amounts.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Structure of the application |
| CSS3 | Styling, responsive layout, and dark mode |
| JavaScript (ES6) | Application logic and transaction management |
| Chart.js | Spending visualization using doughnut charts |
| Browser Local Storage | Persistent transaction data |
| Font Awesome | Icons and visual elements |

## 📂 Project Structure

```text
Personal-Finance-Tracker/
│
├── index.html       # Application structure
├── style.css        # Styling and responsive design
├── script.js        # Application functionality
└── README.md        # Project documentation
```

## 🚀 Getting Started

Follow these steps to run the project locally.

### Prerequisites

- A web browser (Google Chrome, Microsoft Edge, Firefox, etc.)
- Visual Studio Code (recommended)
- Live Server extension (optional)

### Installation

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Navigate to the project directory**

```bash
cd Personal-Finance-Tracker
```

**3. Open the project in Visual Studio Code**

```bash
code .
```

**4. Run the application**

- Open `index.html` in your browser.
- Alternatively, right-click `index.html` and select **Open with Live Server** in VS Code.

No backend server or database installation is required.

## 📖 How to Use

1. Open the application in your browser.
2. Enter a transaction description.
3. Enter the transaction amount.
4. Select the appropriate category.
5. Choose whether the transaction is Income or Expense.
6. Click the **Add** button.
7. View updated financial statistics on the dashboard.
8. Use the category and transaction-type filters to organize the transaction list.
9. Edit or delete transactions when required.
10. Switch between light and dark mode using the theme button.

## 📊 Financial Calculations

The application calculates financial statistics dynamically from the stored transactions.

- **Total Income:** Sum of all income transactions.
- **Total Expenses:** Sum of all expense transactions.
- **Total Balance:** Total income minus total expenses.
- **Transaction Count:** Total number of recorded transactions.

The spending chart groups expense amounts by category to provide a visual overview of spending patterns.

## 💾 Data Persistence

The application uses the browser's **Local Storage API** to store transaction records.

- Transactions are saved automatically when added or updated.
- Changes are retained after refreshing the browser.
- Deleted transactions are removed from stored data.
- All transactions can be cleared using the Clear All option.

**Note:** Data is stored locally in the browser and is not synchronized across devices or browsers.

## 🎯 Learning Outcomes

Through this project, I practiced and strengthened my understanding of:

- Building web page structures using HTML.
- Creating responsive layouts using CSS Grid, Flexbox, and media queries.
- JavaScript DOM manipulation and event handling.
- Working with arrays, objects, and array methods such as `map()`, `filter()`, and `reduce()`.
- Implementing CRUD (Create, Read, Update, Delete) operations.
- Using Local Storage for browser-based data persistence.
- Integrating external JavaScript libraries.
- Creating data visualizations with Chart.js.
- Implementing input validation and interactive user interfaces.

## 🔮 Future Improvements

- Add monthly and yearly financial reports.
- Implement date-range filtering.
- Add transaction search functionality.
- Introduce monthly budgets and spending limits.
- Export transaction history to CSV or PDF.
- Add user authentication and cloud-based data storage.
- Improve accessibility and form validation.


**Developed as a Front-End Web Development Project**

*Built with HTML, CSS, JavaScript, and Chart.js.*
