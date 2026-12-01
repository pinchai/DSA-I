# Install and Test MySQL Server on Windows

**Target platform:** Windows 10 / Windows 11 (64-bit)\
**Example server version:** MySQL Server 9.7\
**Example Windows service name:** `MySQL97`

This guide explains how to download, install, configure, start, and test
MySQL Server on Windows using PowerShell.

> **Important:** If MySQL Server is already installed and the `MySQL97`
> service is running, you can skip the installation section and continue
> with the testing steps.

------------------------------------------------------------------------

## 1. What You Will Install

MySQL Server is a database server that stores and manages data. You can
connect to it using the MySQL command-line client, MySQL Workbench, or
an application.

Main components:

  Component                    Purpose
  ---------------------------- -----------------------------------------
  MySQL Server (`mysqld`)      Runs the database server
  MySQL Client (`mysql`)       Connects to the server and executes SQL
  MySQL Configurator           Configures the server on Windows
  MySQL Workbench (optional)   GUI tool for database administration

## 2. System Requirements

Before installation:

-   Use a supported 64-bit Windows version.
-   Sign in with a Windows account that has administrator privileges for
    installation.
-   Have an internet connection to download the installer.
-   Install the Microsoft Visual C++ 2019 Redistributable required by
    MySQL 9.7.
-   Make sure the computer has enough free disk space for the server and
    databases.

## 3. Download MySQL Server

1.  Open the official MySQL download page:

    https://dev.mysql.com/downloads/

2.  Select **MySQL Community Server**.

3.  Select the Windows 64-bit MSI package for the version you want.

4.  Download the MSI file.

5.  If the website asks you to sign in or create an Oracle account, look
    for the option to continue the download without signing in.

For MySQL 9.7, the MSI package includes MySQL Server and MySQL
Configurator.

Official Windows installation documentation:

https://dev.mysql.com/doc/refman/9.7/en/windows-installation.html

## 4. Install MySQL Server

1.  Find the downloaded `.msi` file.
2.  Right-click it and select **Run as administrator**.
3.  Follow the installation wizard.
4.  Select the MySQL Server components required by your setup.
5.  Complete the installation.
6.  When prompted, open **MySQL Configurator**.

The typical MSI installation directory for MySQL 9.7 is:

``` text
C:\Program Files\MySQL\MySQL Server 9.7
```

The executable files are normally located in:

``` text
C:\Program Files\MySQL\MySQL Server 9.7\bin
```

## 5. Configure MySQL Server

Use MySQL Configurator after installing the MSI.

The exact screens and options may vary by release. Review each setting
before applying it.

Typical configuration tasks include:

1.  Choose the server configuration type appropriate for the computer.
2.  Configure networking.
3.  Set the TCP/IP port. The default is `3306`.
4.  Configure the Windows service.
5.  Choose a service name. This guide uses `MySQL97` as an example.
6.  Configure the server to start automatically with Windows if desired.
7.  Set a strong password for the MySQL `root` account.
8.  Apply the configuration and wait for it to finish.

**Important:** Remember the root password. Do not put it directly into
command examples, scripts, or shared documents.

## 6. Check the MySQL Windows Service

Open PowerShell.

Check the service:

``` powershell
Get-Service MySQL97
```

Example output:

``` text
Status   Name      DisplayName
------   ----      -----------
Running  MySQL97   MySQL97
```

You can also use:

``` powershell
sc.exe query MySQL97
```

Look for:

``` text
STATE : 4 RUNNING
```

Check the service configuration:

``` powershell
sc.exe qc MySQL97
```

Display the executable command registered for the service:

``` powershell
(Get-CimInstance Win32_Service -Filter "Name='MySQL97'").PathName
```

> If your service has a different name, replace `MySQL97` in the
> commands with the actual service name.

## 7. Start, Stop, and Restart MySQL

Run PowerShell as Administrator when service permissions require it.

Start the service:

``` powershell
Start-Service -Name MySQL97
```

Stop the service:

``` powershell
Stop-Service -Name MySQL97
```

Restart the service:

``` powershell
Restart-Service -Name MySQL97
```

Check its status again:

``` powershell
Get-Service MySQL97
```

Alternative commands:

``` powershell
net start MySQL97
net stop MySQL97
```

## 8. Add MySQL to the Windows PATH

Adding the MySQL `bin` directory to `PATH` lets you run `mysql` without
typing its full path.

Default example path:

``` text
C:\Program Files\MySQL\MySQL Server 9.7\bin
```

Steps:

1.  Open Windows Search.
2.  Search for **Environment Variables**.
3.  Select **Edit the system environment variables**.
4.  Click **Environment Variables**.
5.  Under **System variables**, select `Path`.
6.  Click **Edit**.
7.  Click **New**.
8.  Add the MySQL `bin` directory.
9.  Click **OK** to save all changes.
10. Close and reopen PowerShell.

Verify:

``` powershell
mysql --version
```

Example output:

``` text
mysql  Ver 9.7.x for Win64 on x86_64
```

The exact version string depends on the installed release.

### Alternative: Run MySQL Without Changing PATH

In PowerShell, use the call operator `&` before a quoted executable
path:

``` powershell
& "C:\Program Files\MySQL\MySQL Server 9.7\bin\mysql.exe" --version
```

This is important because a quoted executable path followed by
arguments, without `&`, is not the correct PowerShell invocation syntax.

## 9. Connect to MySQL Server

After configuring PATH, run:

``` powershell
mysql -u root -p
```

Enter the root password when prompted.

If PATH is not configured, run:

``` powershell
& "C:\Program Files\MySQL\MySQL Server 9.7\bin\mysql.exe" -u root -p
```

When the connection succeeds, you should see a MySQL prompt similar to:

``` text
mysql>
```

You are now connected to the MySQL server.

## 10. Test the MySQL Server with SQL

Run the following SQL statements inside the `mysql>` prompt.

### 10.1 Check Server Version

``` sql
SELECT VERSION();
```

### 10.2 Check Current User

``` sql
SELECT USER();
```

### 10.3 Check Server Time

``` sql
SELECT NOW();
```

### 10.4 Show Databases

``` sql
SHOW DATABASES;
```

### 10.5 Create a Test Database

``` sql
CREATE DATABASE test_server_db;
```

Select the database:

``` sql
USE test_server_db;
```

### 10.6 Create a Table

``` sql
CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 10.7 Insert Sample Data

``` sql
INSERT INTO students (name, email)
VALUES
    ('Dara', 'dara@example.com'),
    ('Sokha', 'sokha@example.com'),
    ('Sopheak', 'sopheak@example.com');
```

### 10.8 Retrieve Data

``` sql
SELECT * FROM students;
```

Expected result:

``` text
+----+---------+---------------------+---------------------+
| id | name    | email               | created_at          |
+----+---------+---------------------+---------------------+
|  1 | Dara    | dara@example.com    | ...                 |
|  2 | Sokha   | sokha@example.com   | ...                 |
|  3 | Sopheak | sopheak@example.com | ...                 |
+----+---------+---------------------+---------------------+
```

The timestamp values depend on when you run the query.

### 10.9 Update Data

``` sql
UPDATE students
SET name = 'Dara Updated'
WHERE id = 1;
```

Verify:

``` sql
SELECT * FROM students WHERE id = 1;
```

### 10.10 Delete Data

``` sql
DELETE FROM students
WHERE id = 3;
```

Verify:

``` sql
SELECT * FROM students;
```

### 10.11 Exit MySQL

``` sql
EXIT;
```

## 11. Check Whether MySQL Is Listening on Port 3306

Open PowerShell:

``` powershell
Test-NetConnection -ComputerName localhost -Port 3306
```

Look for:

``` text
TcpTestSucceeded : True
```

This indicates that a TCP connection to port `3306` succeeded. If you
configured MySQL to use another port, replace `3306` with that port.

You can also inspect listening ports:

``` powershell
Get-NetTCPConnection -State Listen -LocalPort 3306
```

## 12. Test MySQL Using MySQL Workbench (Optional)

If MySQL Workbench is installed:

1.  Open MySQL Workbench.
2.  Click the `+` icon next to MySQL Connections.
3.  Enter a connection name, such as `Local MySQL 97`.
4.  Set the hostname to `127.0.0.1`.
5.  Set the port to `3306`, or the port configured for your server.
6.  Set the username to `root`.
7.  Click **Test Connection**.
8.  Enter the root password when prompted.

If the connection succeeds, open the connection and execute:

``` sql
SHOW DATABASES;
```

## 13. Troubleshooting

### Problem 1: `mysql` Is Not Recognized

Example:

``` text
mysql : The term 'mysql' is not recognized...
```

Possible cause: MySQL's `bin` directory is not in Windows PATH.

Solution:

1.  Add the MySQL `bin` directory to PATH.
2.  Close and reopen PowerShell.
3.  Run:

``` powershell
mysql --version
```

Or use the full executable path:

``` powershell
& "C:\Program Files\MySQL\MySQL Server 9.7\bin\mysql.exe" --version
```

### Problem 2: PowerShell Reports `Unexpected token 'version'`

Incorrect:

``` powershell
"C:\Program Files\MySQL\MySQL Server 9.7\bin\mysql.exe" --version
```

Correct:

``` powershell
& "C:\Program Files\MySQL\MySQL Server 9.7\bin\mysql.exe" --version
```

### Problem 3: MySQL Service Is Not Running

Check:

``` powershell
Get-Service MySQL97
```

Try starting it:

``` powershell
Start-Service MySQL97
```

If it fails, inspect the service configuration and MySQL error log. The
service name and paths may differ on your computer.

### Problem 4: Cannot Connect to MySQL Server

Example:

``` text
ERROR 2003 (HY000): Can't connect to MySQL server
```

Check:

1.  Is the MySQL Windows service running?
2.  Is MySQL configured to listen on the expected port?
3.  Is the hostname and port correct?
4.  Is another program using the same port?
5.  Does the MySQL error log show a startup problem?

Check the port:

``` powershell
Test-NetConnection localhost -Port 3306
```

### Problem 5: Access Denied for User 'root'

Example:

``` text
ERROR 1045 (28000): Access denied for user 'root'@'localhost'
```

Check that:

-   You are using the correct username.
-   You entered the correct password.
-   You are connecting to the intended MySQL server instance.

Do not repeatedly change passwords or reinstall MySQL before checking
which server instance you are connecting to.

### Problem 6: Service Name Does Not Exist

Example:

``` text
Cannot find any service with service name 'MySQL97'.
```

List MySQL services:

``` powershell
Get-Service *mysql*
```

Use the actual service name returned by the command.

## 14. Useful Commands Summary

  ---------------------------------------------------------------------------------------------------------
  Task                                Command
  ----------------------------------- ---------------------------------------------------------------------
  Check MySQL version                 `mysql --version`

  Check service status                `Get-Service MySQL97`

  Query service status                `sc.exe query MySQL97`

  Check service configuration         `sc.exe qc MySQL97`

  Start MySQL                         `Start-Service MySQL97`

  Stop MySQL                          `Stop-Service MySQL97`

  Restart MySQL                       `Restart-Service MySQL97`

  Connect to MySQL                    `mysql -u root -p`

  Test port 3306                      `Test-NetConnection localhost -Port 3306`

  List MySQL services                 `Get-Service *mysql*`

  Find service executable path        `(Get-CimInstance Win32_Service -Filter "Name='MySQL97'").PathName`
  ---------------------------------------------------------------------------------------------------------

## 15. Final Installation Checklist

Use this checklist to confirm that MySQL Server is installed and
working.

-   [ ] MySQL Server MSI installed successfully.
-   [ ] MySQL Configurator completed successfully.
-   [ ] Root password configured.
-   [ ] MySQL Windows service exists.
-   [ ] MySQL service status is `Running`.
-   [ ] MySQL service startup type is configured as intended.
-   [ ] MySQL `bin` directory added to PATH (optional).
-   [ ] `mysql --version` works.
-   [ ] Successfully connected using `mysql -u root -p`.
-   [ ] `SELECT VERSION();` works.
-   [ ] Created a test database.
-   [ ] Created a test table.
-   [ ] Inserted and retrieved sample records.
-   [ ] TCP connection to the configured MySQL port succeeds.

## References

-   [MySQL 9.7: Installing MySQL on Microsoft
    Windows](https://dev.mysql.com/doc/refman/9.7/en/windows-installation.html)
-   [MySQL 9.7: Choosing an Installation
    Package](https://dev.mysql.com/doc/refman/9.7/en/windows-choosing-package.html)
-   [MySQL 9.7: Windows Postinstallation
    Procedures](https://dev.mysql.com/doc/refman/9.7/en/windows-postinstallation.html)
-   [MySQL Community Server
    Downloads](https://dev.mysql.com/downloads/mysql/)

------------------------------------------------------------------------

**End of Document**
