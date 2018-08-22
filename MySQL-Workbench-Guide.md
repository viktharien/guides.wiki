1) Start MySQL Server:
  mysql.server start;

2) Setup database.yml:
  username - appname;
  password - password;

3) Open Workbench

4) Connect to local instance

5) Create a new schema:
  appname_development;

6) Create another new schema:
  appname_test;

7) Users and Privileges;

8) Add Account:
  Login Name - appname;
  Limit to Hosts Matching - localhost;
  Password - password;
  Confirm Password;

9) Schema Privileges:
  Add Entry:
    Selected Schema - appname_development;

10) Select "ALL" (Apply)

11) Add Entry:
  Selected Schema - appname_test;

12) Select "ALL" (Apply)

13) rails db:migrate:status (Check no Schema exists)

14) rails db:migrate

15) rails db:migrate:status (Check for empty migration table)
