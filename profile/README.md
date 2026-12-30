## SQL procedures as the application

We keep the rules of a system in the database. A write is a procedure, a read is a view, and the application only calls them.

| | |
|---|---|
| [**ambit.studio.app**](https://github.com/ambit-project/ambit.studio.app) | Write a view or a procedure in PostgreSQL, and get the endpoint, the OpenAPI description and the TypeScript client. With a small CRM as the example |
| [**ambit-skills**](https://github.com/ambit-project/ambit-skills) | Skills for Claude Code: how to write such procedures and views in PostgreSQL and SQL Server |
| [**ambit-pg-studio**](https://github.com/ambit-project/ambit-pg-studio) | A desktop editor for PostgreSQL projects kept in SQL files: go to definition, find references, rename. It needs no connection to a database |

All three have the MIT licence. New to the idea? Start with
[how one button goes from SQL to the screen](https://github.com/ambit-project/ambit.studio.app/blob/main/docs/how-it-works.md).
