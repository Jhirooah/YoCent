YoCent – Personal Finance Management System
YoCent is a personal finance management web application for recording income and expenses, organizing transactions, setting monthly budgets, tracking savings goals, planning meals, and reviewing financial activity.

The application is built with a React + Vite frontend, a PHP backend, and a MySQL database. It is configured for local development.
Features
- User accounts – Register, log in, switch accounts, and log out.
- Dashboard – View a summary of financial activity and charts.
- Income management – Add, view, search, filter, edit, and delete income records.
- Expense management – Add, view, search, filter, edit, and delete expense records.
- Categories – Manage income and expense categories.
- Budgets – Set monthly spending limits by expense category and monitor budget usage.
- Savings goals – Create savings targets and record contributions.
- Meal planning – Manage meals and meal categories, and schedule meals in a weekly planner.
- Reports – Filter financial records by period, transaction type, and category; export report data to CSV.
- Settings – Update profile information, user persona, and password.
Technology Stack
Component	Technology
Frontend	React, JavaScript, Vite
Styling	Tailwind CSS
Charts	Chart.js, react-chartjs-2
Routing	React Router
Backend	PHP
Database	MySQL
Local development	XAMPP (Apache and MySQL)


Project Structure
budget-tracker/
├── backend-php/
│   ├── api/
│   │   ├── auth.php
│   │   ├── budgets.php
│   │   ├── categories.php
│   │   ├── dashboard.php
│   │   ├── expenses.php
│   │   ├── income.php
│   │   ├── meals.php
│   │   ├── meal_categories.php
│   │   ├── meal_plans.php
│   │   ├── profile.php
│   │   ├── reports.php
│   │   └── savings.php
│   ├── config/
│   │   └── db.php
│   └── bootstrap.php
├── database/
│   ├── budget_tracker.sql
│   └── backup_before_clean.sql
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
└── README.md
Requirements
Install the following before running the project:
- XAMPP with Apache and MySQL
- Node.js and npm
- A modern web browser
- Git (if you plan to clone or contribute through GitHub)
Installation and Setup
1. Clone the repository
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd budget-tracker
Replace the repository URL with your actual GitHub repository URL.

Alternatively, download the repository as a ZIP file and extract it.
2. Place the project in the XAMPP web directory
Move the project folder into:
C:\xampp\htdocs\budget-tracker
The PHP backend should then be accessible under:
http://localhost/budget-tracker/backend-php/
3. Start Apache and MySQL
1. Open the XAMPP Control Panel.
2. Start Apache.
3. Start MySQL.
4. Confirm that both services are running.
4. Create and import the database
1. Open phpMyAdmin: http://localhost/phpmyadmin.
2. Create a database named:
budget_tracker_db
3. Select the new database.
4. Open the Import tab.
5. Choose database/budget_tracker.sql.
6. Click Import (or Go) and wait for the import to finish.
The project SQL file is intended to initialize the application's database tables.
5. Configure the PHP database connection
Open:
backend-php/config/db.php
The supplied configuration uses the typical XAMPP defaults:
$pdo = new PDO(
    "mysql:host=localhost;dbname=budget_tracker_db;charset=utf8mb4",
    "root",
    "",
    [
        PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    ]
);
If your MySQL username, password, host, or database name is different, update the connection settings to match your local environment. Do not commit real production credentials to GitHub.
6. Install frontend dependencies
Open a terminal in the frontend directory:
cd frontend
npm install
7. Run the frontend
While in the frontend directory, run:
npm run dev
Vite will display a local development URL, normally:
http://localhost:5173
Open that address in your browser. Keep the Vite terminal, Apache, and MySQL running while using the application.
Available Frontend Commands
Run these commands from the frontend directory.
Command	Description
npm install	Install project dependencies.
npm run dev	Start the Vite development server.
npm run build	Build the frontend for production.
npm run preview	Preview the production build locally.
npm run lint	Run ESLint checks.


Backend and API Notes
The PHP API endpoints are located in backend-php/api/. The frontend communicates with the backend through the API service in frontend/src/services/.

The PHP bootstrap starts a session, configures JSON responses and CORS, connects to the database, and checks authentication for protected operations.

The supplied backend CORS configuration allows these frontend origins by default:
- http://localhost:5173
- http://127.0.0.1:5173
If you use a different frontend host or port, update the allowed-origin list in backend-php/bootstrap.php to match your development setup.
First Use
1. Open the frontend URL in your browser.
2. Choose the registration option and create an account.
3. Sign in using the account you created.
4. Add income and expense categories as needed.
5. Record income and expenses.
6. Create budgets and savings goals.
7. Use the dashboard and reports to review your activity.
8. Explore Meal Planning to maintain meals and schedule them.
User Manual
A separate YoCent User Manual can be included in the repository to provide step-by-step instructions for end users. Add the generated YoCent_User_Manual.docx file to the repository (for example, in a docs/ folder) if you want to distribute it with the project.
Troubleshooting
Issue	Things to check
Frontend cannot connect to the backend	Confirm Apache is running and the project is in C:\xampp\htdocs\budget-tracker.
Database connection error	Confirm MySQL is running, the database was imported, and backend-php/config/db.php has the correct credentials.
CORS or request errors	Use one of the configured Vite origins, or update the allowed origins in backend-php/bootstrap.php.
Frontend dependencies are missing	Run npm install inside frontend.
Frontend does not start	Confirm Node.js and npm are installed, then run npm run dev from frontend.
Login or protected pages report an authentication issue	Sign in again and confirm the PHP session and backend requests are working.
Dashboard or report data is empty	Check that you are signed into the expected account and that records exist for the selected period and filters.


Important Notes
- The application uses Philippine peso (₱) amounts in its interface.
- Income and expenses are entered manually; bank synchronization is not included.
- The included PHP database configuration is intended for a local XAMPP setup. Review credentials, CORS, HTTPS, and server configuration before deploying publicly.
- Back up your database regularly.
- Never commit passwords, private keys, production credentials, or other secrets to a public repository.
- Do not upload node_modules/ or generated build output (dist/) to GitHub. These can be recreated using the commands above.
Contributing
1. Fork the repository.
2. Create a branch for your changes.
3. Make and test your changes locally.
4. Commit your work with a clear commit message.
5. Push the branch and open a pull request.
License
No license is specified in the supplied project files. Add a LICENSE file if you intend to grant others permission to use, modify, and distribute this project.
