Getting postgres database up and running is fairly simple. 

- Grab a copy for 32 or 64 bit from http://www.enterprisedb.com/products-services-training/pgdownload#windows
- Install, noting the port number and user/pass
- `pip install psycopg2`, with the PATH set correctly for your Python installation OR grab & install from http://www.lfd.uci.edu/~gohlke/pythonlibs/#psycopg
- test `python -c "import psycopg2"`, if `ImportError`, find libpq.dll (e.g. `c:\program files\postgresql\9.3\bin`) and add it to the PATH.
