I versjon 1.2.3 ble abonnenten sin subscriber database endret til SQLite fra SQL Server Compact.

Konvertering skjer på følgende måte:

Last ned sqlite-tools-win32-x86-3310100.zip fra SQLite Download Page [https://sqlite.org/download.html](https://sqlite.org/download.html):

_A bundle of command-line tools for managing SQLite database files, including the command-line shell program, the sqldiff.exe program, and the sqlite3_analyzer.exe program._

SQL Server Compact to SQLite:
[http://erikej.blogspot.com/2013/03/sql-server-compact-code-snippet-of-week.html](http://erikej.blogspot.com/2013/03/sql-server-compact-code-snippet-of-week.html)
_In order to create a SQLite database for the script file created (c:\temp\nwlite.sql), you can use the sqlite3.exe command line utility like so: sqlite3 nwlite.db < nwlite.sql_

**Eksempel:**

Kopier inn følgende på samme mappe (i dette eksempelet NyTest):

Program:
ExportSqlCe40.exe
sqldiff.exe
sqlite3.exe
sqlite3_analyzer.exe

SQL server compact database:
geosyncDB.sdf

Lage scriptet test.sql:
C:\testSQLCompact2SQlite\NyTest>_ExportSqlCe40.exe "Data Source=C:\testSQLCompact2SQlite\nytest\geosyncDB.sdf" test.sql sqlite_

Import inn i ny sqlite base geosyncDB.db:
_sqlite3 geosyncDBtest.db < test.sql_
