The PiLSi database schema at this point in time is relatively straight forward.  Hopefully it may even remain that way!

There are a range of tables omitted from this overview, as they are mostly permissions related tables that don't really impact typical users.

As a user/tester, here's what you need to know:

- **Regions** are places where caves exist.  Out of the box PiLSi comes configured with the South Australian caving regions.
- **Caves** are individual caves. Each cave belongs to a **Region**.
- **Squeezes** are a squeeze feature found within a cave.  Each squeeze belongs to a **Cave**.
- **Trips** are a caving trip - they can be one or more days.  A trip belongs to a **Region**.
- **Visits** are when you go into a cave on a paricular date.  A visit belongs to a **Trip**, and relate to a specific **Cave**.
- **Attempts** are a record of when you visit a squeeze. An attempt belongs to a **Visit**, and relate to a specific **Squeeze**.

Here's a diagram of the schema with a bunch of confusing lines on it which may or may not help you:

![drawSQL-pisli-schema-export-2024-01-28](https://github.com/hellboy1975/pilsi/assets/68774/6bde5542-77eb-482c-a8b9-f39729eccd4f)

Thanks to [DrawSQL](https://drawsql.app/) for the DB diagram