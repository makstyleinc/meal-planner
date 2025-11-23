It seems like you're encountering a database issue. The error message "Failed query" suggests a problem with either the database connection or the database schema.

Here's how to troubleshoot this:

**1. Verify your `DATABASE_URL`**

Please double-check the `.env` file and ensure that the `DATABASE_URL` is a valid and correct connection string for your PostgreSQL database. It should look like this:

```
DATABASE_URL=postgresql://user:password@host:port/database_name
```

**2. Run Database Migrations**

It's possible that your database schema is out of sync with your application code. To fix this, you can use Drizzle Kit to push the schema changes to your database.

Run the following command in your terminal:

```bash
pnpm drizzle-kit push
```

This command will compare your schema defined in `db/schema.ts` with your database and apply any necessary changes.

**3. Restart the Development Server**

After verifying your `DATABASE_URL` and running the migrations, restart the development server:

```bash
pnpm dev
```

This should resolve the database issue. If you continue to experience problems, please provide any new error messages.
