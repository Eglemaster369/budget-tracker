# Budget Tracker

A personal budget and expense tracker in Java with SQLite. It records expenses, files them into
categories (guessing the category from the description), tracks monthly budgets and prints monthly summaries.

Requirements: JDK 17 or newer and Maven. The only dependency is the `sqlite-jdbc` driver.

## Build and run

    mvn package
    java -jar target/budget-tracker.jar

This opens the Budget Tracker window. Your data is kept in `~/.budget-tracker/budget.db`.
Use `--db path/to/file.db` for a different file.

The text interface is still available with the same database:

    java -jar target/budget-tracker.jar --cli            interactive prompt
    java -jar target/budget-tracker.jar summary last     run one command and exit

## Sharing it on Windows, macOS and Linux

The jar from `mvn package` runs on all three systems with Java 17 or newer (`run.bat` / `run.sh` start it when
placed beside it). For users without Java, `.github/workflows/release.yml` builds downloads that include it:

1. Put this folder in a GitHub repository.
2. `git tag v2.0.0 && git push origin v2.0.0`
3. After the Actions run finishes, the Releases page holds a Windows zip (run `BudgetTracker.exe`), a macOS
   `.dmg` (Apple Silicon), a Linux `.deb` and the jar.

The downloads are not code-signed, so Windows and macOS warn the first time they are opened.
Each user's data stays on their own computer in `~/.budget-tracker/budget.db`.

## The window (version 2.0)

A sidebar switches between four pages (Ctrl+1 to Ctrl+6, Cmd on macOS). The month switcher sits in the header,
and the button at the bottom of the sidebar toggles light and dark mode (remembered between runs).

| Page | What it does |
|---|---|
| Dashboard | Total, daily average, change from last month, budget left, a category donut, a six month trend, the category table and largest expenses. |
| Income | Record money received (salary, business and so on), edit or delete it. The dashboard shows income, balance and savings rate. |
| Expenses | Add an expense (the category is detected from the description, or pick one), search, filter, sort by column, edit (double-click) or delete. |
| Budgets | One card per budget with a progress bar. Amber from 80%, red when over. |
| Reports | Summary for all months or one month, by category and by month, with CSV download. |
| Settings | Currency label, categories, keyword rules, re-apply rules, export to CSV. |

Version 2.0 uses the same database as 1.0, so existing data is picked up as it is.

## Example session

    > currency USD
    > add 45.20 "weekly shop at supermarket"
    Added #1  2026-11-29  USD 45.20  weekly shop at supermarket  [Groceries, auto]
    > add 12.50 "lunch at cafe" -d yesterday
    > add 300 "gift for a friend" -c Shopping
    > budget set Dining 150
    > summary

## Text commands (`--cli`)

| Command | What it does |
|---|---|
| `add <amount> <description> [-c category] [-d date]` | Record an expense. Without `-c` the category is guessed from keyword rules, falling back to Other. |
| `list [-m yyyy-MM\|this\|last\|all] [-c category]` | Show expenses, newest first. Defaults to this month. |
| `edit <id> [-a amount] [-d date] [-c category] [-t description]` | Change an expense. |
| `delete <id>` | Remove an expense. |
| `income add <amount> <source> [-d date]`, `income list`, `income delete <id>` | Record and list money received. |
| `summary [yyyy-MM\|this\|last]` | Total, daily average, change from last month, per-category breakdown with budget status, five largest expenses. |
| `categories`, `category add <name>`, `category remove <name>` | Manage categories. Removing one moves its expenses to Other. |
| `rules`, `rule add <keyword> <category>`, `rule remove <keyword>` | Manage the keyword rules used for auto-categorising. |
| `budget`, `budget set <category> <amount>`, `budget remove <category>` | Monthly limit per category. A warning appears when an expense takes a category over, or past 80% of, its limit. |
| `recategorize` | Re-apply the rules to expenses currently filed under Other. |
| `export <file.csv> [-m yyyy-MM\|all]` | Write expenses to CSV. |
| `currency <label>` | Label shown beside amounts, for example `USD`. |

Dates are `yyyy-MM-dd`, `today` or `yesterday`. Put names with spaces in double quotes.

## How it works

- Amounts are stored as whole hundredths in an `INTEGER` column, so totals never pick up rounding errors.
- Keyword rules match whole words, so `bus` matches "bus fare" but not "business cards". When several rules
  match, the longest keyword wins ("phone bill" beats "phone").
- Schema: `categories`, `expenses`, `budgets`, `keyword_rules`, `settings` (see `Database.java`).
  Foreign keys and `CHECK` constraints are enforced by SQLite.

## Layout

    src/main/java/budget/
      Main.java        entry point: opens the window, or the text interface with --cli
      Cli.java         text commands, parsing and output formatting
      gui/             the Swing window: one class per page, plus theme, custom controls and charts
      Store.java       every SQL statement (all parameterised)
      Database.java    connection, schema, starter categories and rules
      Reports.java     monthly summary calculations
      Categorizer.java keyword matching
      Money.java       parsing and formatting of amounts
      Models.java      record types
    src/test/java/budget/SelfTest.java   dependency-free checks for the logic that doesn't need a database

Run the checks without Maven:

    javac -d out src/main/java/budget/*.java src/test/java/budget/SelfTest.java && java -cp out budget.SelfTest
