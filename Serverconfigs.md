# Logrotate + Tomcat
## Default situation
With the default configuration under Ubuntu 20.04, the following log files are written into `/var/log/tomcat9`:
- `catalina.out`
- `catalina.<date>.log`
- `localhost_access_log.<date>.log`
- `localhost.<date>.log`

Tomcat does not cleanup old files, but logrotate does. There is a configuration in `/etc/logrotate.d/tomcat9`, but this will only affect `catalina.out` by default.

## Necessary changes
### Part 1: Prevent tomcat9 from writing dates into filenames
(coming soon)
### Part 2: Use logrotate to manage all kinds of files
(coming soon)