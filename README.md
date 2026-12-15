# Personal Expense Tracker Backend

A modular Flask REST API backed by SQLite for managing personal expenses.

## Run

```bash
python -m pip install -r requirements.txt
flask --app app.main run
```

The SQLite database defaults to `expenses.db`. Set `EXPENSE_DB_PATH` to use another file.

## API

- `POST /expenses` creates an expense.
- `GET /expenses` lists expenses. Optional query parameters: `title`, `category`, `start_date`, and `end_date`.
- `GET /expenses/<id>` retrieves an expense.
- `PUT /expenses/<id>` updates supplied fields.
- `DELETE /expenses/<id>` deletes an expense.
- `GET /expenses/summary/total` returns the total amount.
- `GET /expenses/summary/categories` returns totals and counts grouped by category.

Dates must use `YYYY-MM-DD`; required fields are `title`, `amount`, `category`, and `date`.
