* **View User-defined Functions in Server :**
  ```
  SELECT prosrc FROM pg_proc WHERE proname = 'functionname';
  ```

* [PostgreSQL LIKE](http://www.postgresqltutorial.com/postgresql-like/)  

  PostgreSQL also provides some operators that act like the LIKE, NOT LIKE, ILIKE and NOT ILIKE operator as shown below:

  * ~~ is equivalent to LIKE
  * ~~* is equivalent to ILIKE
  * !~~ is equivalent to NOT LIKE
  * !~~* is equivalent to NOT ILIKE

* [Adding Column to Table with default value](https://stackoverflow.com/questions/11938621/postgresql-add-boolean-column-to-table-set-default) :   
  ```sql
  ALTER TABLE users
    ADD COLUMN "priv_user" BOOLEAN NOT NULL DEFAULT FALSE;
  ```