# LogRotate Configuration (Windows Adaptation)

This documentation is adapted from the Linux `logrotate` man page, with notes on differences and unsupported features in the **LogRotateWin** version for Windows.

## Synopsis

```bash
logrotate [-dv] [-f|--force] [-s|--state file] config_file ..
```

## Description

`logrotate` is designed to ease administration of systems that generate large numbers of log files. It allows automatic rotation, compression, removal, and mailing of log files. Each log file may be handled daily, weekly, monthly, or when it grows too large.

Normally, `logrotate` is run as a daily scheduled task.

## Options

| Option | Description |
| :--- | :--- |
| **-d** | Turns on debug mode and implies `-v`. No changes will be made to the logs or to the `logrotate` state file in this mode. |
| **-f**, `--force` | Tells `logrotate` to force the rotation, even if it doesn't think this is necessary. |
| **-s**, `--state <statefile>` | Tells `logrotate` to use an alternate state file. The default is `logrotate.status` in the installation folder. |
|       , `--usage` | Prints a short usage message. |
| **-v**, `--verbose` | Turns on verbose mode. |

## Configuration File Example

A typical configuration file structure, showing global settings and per-log file directives:

```conf
# sample logrotate configuration file

compress
smtpserver mail.mymailserver.com
smtpport 25
nosmtpssl
smtpuser username
smtpuserpwd password

c:\windows\logfiles\logfile.log {
    rotate 5
    weekly
    prerotate
        net stop service
    endscript
    postrotate
        net start service
    endscript
}

"c:\my test\log1.log" c:\test2\logfile2.log {
    rotate 5
    mail www@my.org
    size 100k
    sharedscripts
    prerotate
        net stop service2
    endscript
    postrotate
        net start service2
    endscript
}

"c:\program files\application**" {
    # This section matches all files in all subfolders of c:\program files\application
    monthly
    rotate 2
    olddir "c:\program files\application\oldlogs"
    missingok
    postrotate
        c:\someprogram.exe
    endscript
    nocompress
}
```

## Directives

| Directive | Description |
| :--- | :--- |
| **compress** | Old versions of log files are compressed with **.NET Zip compression** by default. |
| **copy** | Make a copy of the log file, but don't change the original at all. The `create` option will have no effect. |
| **copytruncate** | Truncate the original log file in place after creating a copy, instead of moving the old log file. Useful for programs that cannot close their logfile. |
| **create** *mode* *owner* *group* | Immediately after rotation (before `postrotate`), a new log file is created. Attributes may be omitted. Disabled by `nocreate`. |
| **daily** | Log files are rotated every day. |
| **dateext** | Archive old versions of log files adding a date extension like `YYYYMMDD` instead of simply adding a number. Configurable with `dateformat`. |
| **dateformat** *format\_string* | Specify the extension for `dateext` using `strftime(3)` notation (only `%Y`, `%m`, `%d`, and `%s` are allowed). Default is `-%Y%m%d`. |
| **delaycompress** | Postpone compression of the previous log file to the next rotation cycle. Only effective with `compress`. |
| **extension** *ext* | Log files with this extension keep it after rotation (e.g., `mylog.foo` rotates to `mylog.1.foo.gz`). |
| **ifempty** | Rotate the log file even if it is empty (default). |
| **include** *file\_or\_directory* | Reads the file or all files in a directory as if they were inline. Cannot appear inside a log file definition. |
| **mail** *address* | When a log is rotated out-of-existence, it is mailed to *address*. Only works if `smtpserver` is also configured. |
| **mailfirst** | When using `mail`, mail the just-rotated file, instead of the about-to-expire file. |
| **maillast** | When using `mail`, mail the about-to-expire file (default). |
| **maxage** *count* | Remove rotated logs older than *count* days. |
| **minsize** *size* | Log files are rotated when they grow bigger than *size* bytes, but **not before** the specified time interval (e.g., `daily`). |
| **missingok** | If the log file is missing, go on to the next one without issuing an error message. |
| **monthly** | Log files are rotated the first time `logrotate` is run in a month. |
| **nocompress** | Old versions of log files are not compressed. |
| **nocopy** | Do not copy the original log file (overrides `copy`). |
| **nocopytruncate** | Do not truncate the original log file (overrides `copytruncate`). |
| **nocreate** | New log files are not created (overrides `create`). |
| **nodelaycompress** | Do not postpone compression (overrides `delaycompress`). |
| **nodateext** | Do not archive with a date extension (overrides `dateext`). |
| **nomail** | Don't mail old log files. |
| **nomissingok** | If a log file does not exist, issue an error (default). |
| **noolddir** | Logs are rotated in the same directory (overrides `olddir`). |
| **nosharedscripts** | Run `prerotate` and `postrotate` scripts for every log file (default, overrides `sharedscripts`). |
| **noshred** | Do not use secure deletion when removing log files. |
| **nosmtpssl** | Disables using SSL to send email. |
| **notifempty** | Do not rotate the log if it is empty (overrides `ifempty`). |
| **olddir** *directory* | Logs are moved into *directory* for rotation. The directory must be on the same physical device. |
| **postrotate/endscript** | Lines executed after the log file is rotated (using `cmd`). Must appear inside a log file definition. |
| **prerotate/endscript** | Lines executed before the log file is rotated (using `cmd`) and only if rotation will occur. Must appear inside a log file definition. |
| **firstaction/endscript** | Lines executed once before all log files that match the pattern are rotated. |
| **lastaction/endscript** | Lines executed once after all log files that match the pattern are rotated. |
| **rotate** *count* | Log files are rotated *count* times before being removed or mailed. If *count* is 0, they are removed immediately. |
| **size** *size* | Log files are rotated when they grow bigger than *size* bytes. Sizes can use suffixes (e.g., `100k`, `10M`, `1G`). Mutually exclusive with time intervals. |
| **sharedscripts** | `prerotate` and `postrotate` scripts are run only once for the entire pattern match, not once per log file. This option implies `create`. |
| **shred** | Delete log files using a secure shredding algorithm (off by default). |
| **shredcycles** *count* | Overwrite log files *count* times before deletion (default is 3). |
| **start** *count* | The number to use as the base for rotation (e.g., if set to 9, logs start with `.9` extension). |
| **smtpfrom** *fromaddress* | Sets the "from" email address for outgoing emails. |
| **smtpport** *port* | Sets the TCP/IP port number for SMTP connection (default is 25). |
| **smtpserver** *hostname* | Sets the hostname or IP address of the target SMTP server. |
| **smtpssl** | Emails will be sent using SSL. |
| **smtpuser** *username* | Sets the username for SMTP authentication. |
| **smtpuserpwd** *password* | Sets the password for SMTP authentication (stored in clear text). |
| **tabooext** *[+] list* | Changes the list of ignored extensions for the `include` directive. |
| **weekly** | Log files are rotated if the current weekday indicates a new week has passed since the last rotation. |
| **yearly** | Log files are rotated if the current year is not the same as the last rotation. |

-----

## ⛔ Deprecated Directives (Windows Port)

The following directives from the Linux version are **unsupported** or have been replaced in the `LogRotateWin` port.

| Deprecated Directive | Reason for Deprecation |
| :--- | :--- |
| **-m, --mail** (Command Line) | Replaced by mandatory configuration file directives (`smtpserver`, etc.) for email settings. |
| **compresscmd** | Replaced by built-in **.NET Zip compression**. No external command is needed or configurable. |
| **uncompresscmd** | Replaced by built-in **.NET Zip decompression**. |
| **compressoptions** | Irrelevant, as the external compression command is no longer used. |

-----

## Files

  * `logrotate.status` - Default state file.
  * `logrotate.conf` - Default configuration file name.