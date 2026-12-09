# LearNoor

A CRM for education centres, written in C++17. It keeps one record of every student, group, lesson and payment, and tells the right person when something needs action: who owes money, who keeps missing lessons, and what to do today.

Course project for Computer Programming (4-CPR-10-386), Fall 2026-2027.

![The Today page: the call list, worst balance first](docs/img/call-list.png)

## What it does

- **Three roles, three menus.** The director sees everything and creates staff accounts. The manager handles students, groups, payments and reports. The teacher marks attendance for their own groups only.
- **Students and groups.** Add, list, search, enrol and remove students. Money is stored in UZS.
- **Payments** add to a student's balance.
- **Attendance.** A teacher marks a lesson. Every enrolled student is charged the group's price, present or absent. A balance below zero is a debt.
- **Four alert rules** write messages into inboxes (see below). The same alert is not sent again while an unread one about the same student exists.
- **Daily action list.** Today's lessons, the students to call (lowest balance first), and attendance warnings.
- **Monthly report** saved as a CSV file in `reports/`.
- **A browser interface** (`web/`) that calls the same C++ modules, so every rule exists in one place.

## Quick start

You need a C++17 compiler (`g++`). The web interface also needs Node.js (tested with v22; it uses no packages). Run every command from the project root, because the program reads the `data/` folder.

### Console program

```
g++ -std=c++17 src/*.cpp -o learnoor
./learnoor            (Windows: .\learnoor.exe)
```

Demo logins: `admin` / `admin123` (director), `manager` / `manager123`, `teacher` / `teacher123`.

The program edits `data/*.txt`. `git restore data/` brings the sample data back.

### Tests

```
g++ -std=c++17 -Wall -Wextra -Isrc tests/test.cpp src/storage.cpp src/accounts.cpp src/students.cpp \
    src/attendance.cpp src/alerts.cpp src/daily.cpp src/reports.cpp src/table.cpp -o test
./test
```

On Windows, `tests\run_tests.bat` does the same. There are 24 tests; the last line printed is `ALL TESTS PASSED`.

### Web interface

On Windows: `web\run_web.bat`, then open http://localhost:3000.

On Linux or macOS:

```
g++ -std=c++17 -Isrc web/engine/api.cpp src/accounts.cpp src/alerts.cpp src/attendance.cpp \
    src/daily.cpp src/reports.cpp src/storage.cpp src/students.cpp -o web/engine/engine
node web/server.js
```

To open it from a phone on the same wifi, use `web\run_web_wifi.bat`. It prints the address to type on the phone. Windows may ask to allow Node.js through the firewall.

| Variable | Meaning | Default |
|---|---|---|
| `PORT` | port to listen on | 3000 |
| `HOST` | address to listen on | `127.0.0.1` (`0.0.0.0` when `PORT` is set) |
| `DEMO_RESET_MINUTES` | every N minutes, copy `data-sample/*.txt` over `data/` | off |

The web server has no HTTPS and keeps sessions in memory. It is meant for a local demo, not for the open internet. A `Dockerfile` is included; it has not been tested.

## How it works

```
 main.cpp (menus, cin / cout)         web/public  ->  web/server.js  ->  web/engine/api.cpp (JSON)
             \                                                              /
              +----  accounts  students  attendance  alerts  daily  reports  table  ----+
                                          |
                                     storage.cpp      the only file that reads or writes files
                                          |
                                  data/*.txt  (six files)
```

Two rules shape the code:

1. All logic lives in functions that take values and return results. Only `main.cpp` uses `cin` and `cout`. This is why a web layer could be added without rewriting any rule.
2. Only `storage.cpp` touches files. At startup `loadAll` reads the six files into one `Database` (vectors of structs). After every change the file is rewritten; if saving fails, the change in memory is undone.

### Alert rules

| # | Rule | Goes to |
|---|---|---|
| 1 | Low balance: fewer than 2 lessons paid for | managers |
| 2 | Debt: balance below 0 (directors hear about it each time the number of debtors reaches 20, 40, 60...) | managers |
| 3 | Absent from the group's last 2 lessons | group's teacher and managers |
| 4 | Attendance under 70% once the group has 4 or more lessons | group's teacher and managers |

### Data files

One record per line, fields separated by `|`, lists separated by commas. Dates are `YYYY-MM-DD`.

| File | Fields |
|---|---|
| `accounts.txt` | `id\|username\|passwordHash\|fullName\|role` |
| `students.txt` | `id\|fullName\|phone\|parentName\|parentPhone\|balance\|groupIds` |
| `groups.txt` | `id\|name\|teacherId\|pricePerLesson\|days\|studentIds` |
| `payments.txt` | `id\|studentId\|amount\|date` |
| `lessons.txt` | `id\|groupId\|date\|presentIds\|absentIds` |
| `messages.txt` | `id\|toId\|type\|studentId\|text\|date\|read` |

Text typed by users may not contain `|`, because it would break the line; `isSafeText` refuses it before anything is saved.

## Project layout

```
src/        the C++ modules (one .h/.cpp pair each), structs.h, main.cpp
tests/      test.cpp with plain asserts, run_tests.bat
web/        engine/api.cpp (C++ bridge), server.js (Node), public/ (the pages)
data/       sample data, six text files
reports/    monthly CSV reports are written here
docs/img/   the screenshot shown at the top of this file
```

## Known limits

- The password hash (djb2 with a modulus) is a teaching hash and is not secure. A real system needs a salted, slow hash such as bcrypt.
- Plain text files are simple but are rewritten whole, and nothing protects them if the console program and the web server run at the same time. The web server queues its own requests.
- Joining and leaving a group are not stored with dates, so history is limited.

## Team

| Name | Part |
|---|---|
| Quvonchbek Sheraliyev | accounts, daily list, reports, tables |
| A'zam Irgashev | structs, file storage, alerts, menus |
| Azizbek Ismatilloyev | students, groups, payments, attendance |
