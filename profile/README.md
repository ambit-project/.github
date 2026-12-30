## SQL procedures as the application

We keep the rules of a system in the database. A write is a procedure, a read is a view, and the application only calls them. The HTTP API is made
from the database, so nobody writes endpoints by hand.

| | |
|---|---|
| [**ambit.studio.app**](https://github.com/ambit-project/ambit.studio.app) | The library that makes an API from PostgreSQL, and the example project below |
| [**ambit-skills**](https://github.com/ambit-project/ambit-skills) | Skills for Claude Code: how to write such procedures and views in PostgreSQL and SQL Server |
| [**ambit-pg-studio**](https://github.com/ambit-project/ambit-pg-studio) | A desktop editor for PostgreSQL projects kept in SQL files: go to definition, find references, rename. It needs no connection to a database |

### The example project

[Ambit Studio](https://github.com/ambit-project/ambit.studio.app) is a small CRM with projects and invoices. It has 115 operations made from views,
functions and procedures.

[![A board with leads in three stages](https://raw.githubusercontent.com/ambit-project/ambit.studio.app/main/docs/screens/leads.png)](https://github.com/ambit-project/ambit.studio.app)

Only Docker is needed to try it:

```bash
git clone https://github.com/ambit-project/ambit.studio.app
cd ambit.studio.app
./start.sh --seed     # then open http://localhost:7510/quicklogin
```

New to the idea? See [how one button goes from SQL to the screen](https://github.com/ambit-project/ambit.studio.app/blob/main/docs/how-it-works.md).
All three have the MIT licence.
