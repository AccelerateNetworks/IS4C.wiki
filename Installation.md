* [System Requirements](#system-requirements)
* [Downloading CORE](#downloading-core)
* [Installing Fannie](#installing-fannie)
* [Installing POS](#installing-pos)
* [Performance Tuning](#performance-tuning)

## System Requirements
CORE-POS is a web based system. It requires a web server,
a database server, and PHP.
* PHP must be version 5.3+
* Apache2+ is the only webserver in production usage. CORE-POS does
  not rely on any Apache-specific features so other web servers will
  likely work if desired.
* MySQL (or MariaDB) 5+ is the only database server in production usage.
  Microsoft SQL Server has been supported in the past and is
  probably usable still with minimal effort. Adding support for 
  additional flavors of SQL is not out of the question but would
  involve some work.
* PHP must be configured with support for your chosen DB. Using PDO or
  mysqli with MySQL/MariaDB is highly recommended. The POS installation
  also requires support for sockets. Some features may require additional
  PHP modules.
  * Integrated card processing requires cURL and OpenSSL
  * Zip is required to import zipped CSV files
  * gettext and intl are required for full language support
  * LDAP is required for LDAP authentication on Fannie

## Downloading CORE
You can download CORE directly, or you can clone a copy via git.
Using git is recommended as it makes tracking changes and updates easier.
To download a copy, use the [Releases](https://github.com/CORE-POS/IS4C/releases) page.
Unpack the archive somewhere under your web server root.
 
To download a copy via git, first decide whether you want to do any code editing.
If you do, it will be easier to first create your own fork of the project. Sign
up for a github account (if necessary), go to the [project](https://github.com/CORE-POS/IS4C)
page, and use the **Fork** button in the upper right. Non-developers can skip this
step.

These instructions assume you are using git from the command line. Github has extensive
documentation if you go a different route. The goal is to clone the repository somewhere
under your web server root.
```
$ cd /path/to/webroot
$ git clone https://github.com/CORE-POS/IS4C.git
```

If you are using your own fork, substitute your fork's URL in the clone step. To
maintain a reference in your fork to the upstream project, type:
```
$ git remote add uptream https://github.com/CORE-POS/IS4C.git
```

## Installing Fannie
First [Download CORE](#Download-CORE) as described above. 
* Locate the directory named **fannie** in the downloaded folder. 
  Inside **fannie** is a file named **config.php.dist**.
  Make a copy of this named **config.php**.
* Now open a browser and navigate to **fannie/install/** in the
  downloaded folder.
  * If it says config.php is missing, double check this
    first step.
  * If it says config.php is not writable, follow the on screen
    steps to resolve. config.php must be writable by the web server
    to save its configuration.
* Fill in the the server database host, type, name, and password.
  You may specify different database names for operational, transaction,
  and archive data if desired.
* Click **Save Configuration** at the bottom of the page. If the database
  connection fails you will see an error message detailing the problem.
  Otherwise Fannie will create all of the database structures it
  requires. This may take a little while to complete. Any errors with
  specific tables or views will be noted on screen.

## Installing POS
First [Download CORE](#Download-CORE) as described above. 
* Locate the directory named **pos/is4c-nf** in the downloaded folder. 
  Inside **pos/is4c-nf** is a file named **ini.php.dist**.
  Make a copy of this named **ini.php**.
* Now open a browser and navigate to **pos/is4c-nf/install/** in the
  downloaded folder.
  * If it says ini.php is missing, double check this
    first step.
  * If it says ini.php is not writable, follow the on screen
    steps to resolve. ini.php must be writable by the web server
    to save its configuration.
* Fill in the **lane** database host, type, name, and password. You
  may specify different database names for operational and transaction
  data if desired. The **server** database host, type, name, and password
  should refer to a Fannie server's transaction database. If you do not
  have a Fannie server, you can simply leave this blank or use the **lane**
  values so the single machine fills both roles. In the latter setup, the
  server database name must be different than the lane operational and
  transaction database names.

## Performance Tuning
CORE should work just fine without any special tuning but this section includes a handful of ideas. Optimizing the performance of PHP, Apache, and MySQL are all well-worn topics and most advice online is good. The only major difference in the case of POS is that network time is not a major consideration so something like gzip compression that uses extra CPU to reduce the request body size may not be a good tradeoff.

### Apache Suggestions
* Set AllowOverride to None. Disabling .htaccess files means the server doesn't need to search for them before processing a request.
* Set Options +FollowSymLinks so the server can skip checking whether or not a file is a symlink.
* Set KeepAlive On. In particular on the lane there's no reason to close connection between requests.
* Disable the access log to reduce disk I/O (find the line(s) that start with CustomLog and comment them out).
* Comment out or remove LoadModule directives for modules you aren't using. This reduces Apache's memory usage.

### PHP Suggestions
* Disable modules you aren't using. The bare minimum is a driver for your database (typically mysqli, PDO, or mysql). POS also requires sockets. Integrated card processing requires cURL and OpenSSL. LDAP is required for LDAP-based authentication. Some spreadsheet report formats may require DOM, XSL, and Pear.
* Use APC (just enabling the module should enable caching in most configurations)
* Try FastCGI instead of mod_php (and report back whether or not it helps!)

### MySQL
* Disable DNS lookups. Either put "skip-name-resolve" in my.cnf so lookups don't occur at all or put common clients in the OS' hosts file so lookups are near instantaneous.
* Convert tables to InnoDB storage engine. CORE never requires a specific storage engine and will use the server's default when creating tables.
* Ensure tables have consistent character set and collation. Again CORE will always use the server's default when creating tables. However, if you're moving data between servers with different settings using mysqldump you could end up with mismatches that slow performance.
* Use a dedicated database server (Fannie only). Hosting Apache and MySQL on separate machines may well improve the performance of both but the database is most often the bottleneck.