<div align="center">

# The database is the application

**A write is a procedure. A read is a view. The HTTP API is made from them.**

The rules are in one place, and nobody writes endpoints by hand.<br />
Everything here is open source, with the MIT licence.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ambit-project/.github/main/profile/images/studio-dark.png" />
  <img src="https://raw.githubusercontent.com/ambit-project/.github/main/profile/images/studio-light.png" alt="Ambit Studio: won sales by month, the pipeline and tasks" />
</picture>

<sub><a href="https://github.com/ambit-project/ambit.studio.app">Ambit Studio</a>, a small CRM. More than 130 of its operations are made from views, functions and procedures.</sub>

</div>

## The idea

You write a view:

```sql
create or replace view crm_app.contacts as
select k.id, k.company_id, k.name, k.position, k.phone, k.email,
       k.xmin::text::bigint as row_version
from crm.contacts as k;
```

You get an endpoint with filters, sorting and pages, its OpenAPI description, and a typed client:

```ts
crmContactsList({ companyId, sort: "name" }); // GET /api/crm/contacts?companyId=…&sort=name
```

[How one button goes from SQL to the screen](https://github.com/ambit-project/ambit.studio.app/blob/main/docs/how-it-works.md) ·
[What it costs](https://github.com/ambit-project/ambit.studio.app/blob/main/docs/logic-in-postgresql.md#what-it-costs) ·
[When not to use it](https://github.com/ambit-project/ambit.studio.app#when-not-to-use-it)

## Projects

| Project | What it is for |
|---|---|
| [**Ambit&nbsp;Studio**](https://github.com/ambit-project/ambit.studio.app) | The library that makes an API from PostgreSQL, and a whole system built with it: a CRM with offers, projects and invoices |
| [**PG&nbsp;Studio**](https://github.com/ambit-project/ambit-pg-studio) | A desktop editor for databases kept in SQL files. Go to a definition, find every use, rename a column. It needs no connection to a database |
| [**Skills&nbsp;for&nbsp;Claude&nbsp;Code**](https://github.com/ambit-project/ambit-skills) | They teach Claude Code to write such procedures and views, in PostgreSQL and SQL Server |

## Try Ambit Studio

Only Docker is needed.

```bash
git clone https://github.com/ambit-project/ambit.studio.app
cd ambit.studio.app
./start.sh --seed     # then open http://localhost:7510/quicklogin
```

## Edit the SQL in PG Studio

[![A procedure in PG Studio, with the signature of a function and every use of a table](https://raw.githubusercontent.com/ambit-project/.github/main/profile/images/pg-studio.png)](https://github.com/ambit-project/ambit-pg-studio)

For Linux, as a [`.deb` package](https://github.com/ambit-project/ambit-pg-studio/releases/latest).
