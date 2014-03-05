Getting postgres database up and running isn't too difficult on Windows:

- Grab a copy for 32 or 64 bit from http://www.enterprisedb.com/products-services-training/pgdownload#windows
- Install, noting the port number and user/pass
- `pip install psycopg2`, with the PATH set correctly for your Python installation OR grab & install from http://www.lfd.uci.edu/~gohlke/pythonlibs/#psycopg
- test `python -c "import psycopg2"`, if `ImportError`, find libpq.dll (e.g. `c:\program files\postgresql\9.3\bin`) and add it to the PATH.
- open pgAdmin, right click databases (in the tree, l.h.s.), add database, named tvb, click ok; close pgadmin
- stop, clean and start (this deletes all data!) 
- in settings, select postgresql and edit the port number (if not default 5432) and password
- validate db (should be ok), if not, look at output in terminal to see why 
