# Reverse OJ

A web-based online judge for practicing programming problems, participating in contests, and sharing programming knowledge.

Built for the **CSEKU Web Programming Lab, 2024**, using **Node.js, Express, EJS, and MySQL/MariaDB**.

## Screenshots

### Community Blog

The blog page includes fields for a title, subtitle, content, and author.

![Reverse OJ blog page showing the new-post form](docs/screenshots/blog-page.png)

### Contest Standings

A photograph of the standings page showing participants, problem counts, and solved problems.

![Reverse OJ contest standings displayed on a lab computer](docs/screenshots/contest-standings.png)

## Project Demonstration

Reverse OJ running in a computer lab.

![Reverse OJ running on a workstation during a lab demonstration](docs/screenshots/lab-demonstration.png)

## Features

### For Participants

- **User accounts** — Sign up, log in, and manage your profile.
- **Problem archive** — Browse published problems and read PDF problem statements.
- **Code submissions** — Submit solutions in **Python** or **C++**.
- **Judging feedback** — Compare program output with expected results and receive verdicts.
- **Programming contests** — Browse contests, register, and access contest problems.
- **Contest standings** — View rankings based on accepted submissions.
- **Community blogs** — Read and publish posts.

### For Administrators

- **Problem setting** — Upload a PDF statement, input file, and expected output file.
- **Problem management** — Publish, hide, or delete problems.
- **Contest management** — Create and edit contests, assign problems, and view registered participants.
- **User management** — View, update, and delete user records from the admin dashboard.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Server | Node.js, Express |
| Templates | EJS |
| Styling | Tailwind CSS |
| Database | MySQL/MariaDB through `mysql2` |
| Authentication | Express sessions and cookies |
| File uploads | Multer |
| Judge execution | Node.js child processes, Python 3, and GCC/G++ |

## Getting Started

### Prerequisites

- Node.js and npm
- MySQL or MariaDB; the included database dump was exported from MariaDB 10.4
- Python 3 and G++ for judging submissions
- GNU `timeout` for the contest judge; Linux or WSL is suitable
- Internet access for the Tailwind CSS resources loaded by the templates

### 1. Clone the Repository

```bash
git clone https://github.com/Sourav-017/REVERSE-OJ-cseku_wpl_2024-.git
cd REVERSE-OJ-cseku_wpl_2024-
```

### 2. Install Dependencies

```bash
npm ci
```

### 3. Set Up the Database

Create the database, then import the included dump:

```bash
mysql -u YOUR_DB_USER -p -e "CREATE DATABASE oj CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;"
mysql -u YOUR_DB_USER -p oj < oj.sql
```

The routes use a `problems.Status` column that is missing from the included dump. After a fresh import, add it:

```sql
USE oj;
ALTER TABLE problems ADD COLUMN Status TINYINT NOT NULL DEFAULT 1;
```

A value of `1` makes a problem visible in the archive. Newly uploaded problems are inserted with `Status = 0` and can be published from the admin panel.

Update `db.js` with your local database settings:

```javascript
const connection = mysql.createConnection({
  host: "localhost",
  user: "YOUR_DB_USER",
  password: "YOUR_DB_PASSWORD",
  database: "oj",
});
```

The current application reads these settings directly from `db.js`.

### 4. Start the Application

Run the command from the repository root so the upload paths resolve correctly:

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000).

The server uses port `3000` by default. On Linux or WSL, choose a different port with:

```bash
PORT=3001 npm start
```

## Using Reverse OJ

1. Create an account at `/auth/signup`, then log in at `/auth/login`.
2. Open **Problems** to browse the archive.
3. Select a problem, read its PDF statement, and submit a Python or C++ solution.
4. Open **Contests**, register for a contest, and access its problems once it starts.
5. Check contest standings to view participant rankings.
6. Visit **Blogs** to read or publish a post.

Administrators sign in at `/admin_login`. Admin accounts are stored separately in the `admins` table.

For judging to work, each problem needs matching files in `temp/`:

```text
input_<problemId>.txt
output_<problemId>.txt
```

The problem upload route creates these files automatically for new problems. Imported database records also need their corresponding test files; not every input file in the repository has a matching output file.

## Project Structure

```text
REVERSE-OJ-cseku_wpl_2024-/
├── docs/screenshots/         # Application screenshot and demonstration photos
├── app.js                    # Express setup, routes, and server startup
├── db.js                     # Database connection
├── oj.sql                    # Database schema and sample records
├── package.json              # Dependencies and npm scripts
├── routes/
│   ├── auth.js               # Participant signup and login
│   ├── problems.js           # Problem archive and practice judging
│   ├── setProblem.js         # Problem and test-file uploads
│   ├── contests.js           # Contest browsing and registration
│   ├── contestSubmission.js  # Contest judging and standings
│   ├── admin.js              # Administrative actions
│   ├── admin_login.js        # Administrator authentication
│   └── blogs.js              # Blog posts
├── views/                    # EJS pages and shared templates
├── public/                   # Images, styles, and other static assets
├── files/                    # Uploaded PDFs and test files
└── temp/                     # Judge input, output, and submission files
```

## Development Notes

- `npm start` launches `app.js`, which starts the HTTP server directly.
- The `npm run dev` script expects `nodemon`, which is not included in the current dependencies.
- Submitted code runs as local child processes without an isolated execution sandbox. Use the current judge in a controlled local environment with trusted submissions.

## Contributors

See the [contributors page](https://github.com/Sourav-017/REVERSE-OJ-cseku_wpl_2024-/graphs/contributors) for the project team.
