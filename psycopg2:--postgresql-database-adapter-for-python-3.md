Reference: http://www.postgresqltutorial.com/postgresql-python/

## Manage a connection
In order to connect to a psql (postgresql) database, you have to `import psycopg2` (the py adapter itself) and `from config import config` (importing parameters from local database.ini).
The code then reads
```
conn = None
conn = psychopg2.connect(**params)  # connect to the database
```
After use, the connection is closed with
```
conn.close()
```

## Execute statements
After having connected to the database server, in order to perform any action you have to create a _cursor_:
```
cur = conn.cursor() # create the cursor
cur.execute(...)
...
```
A cursor on which a statement has been performed is then used with
```
cur.fetchone()
```
where `fetchone` returns a single tuple (_a single row_) and can be replaced by `fetchmany(size)` (returns an array of `size` rows) or `fetchall()` (which returns of course all the rows). In case of empty rows, `fetchone()` returns a `None` tuple, while the other methods return an empty list. 
Finally,
```
cur.close()
```
closes the cursor.
For example, in order to _get the psql version_:
```
cur.execute('SELECT ...')
db_version = cur.fetchone() # returns the version
```

