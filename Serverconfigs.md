# Tomcat / Logrotate
- `/etc/tomcat9/server.xml`: Search for `<Valve className="org.apache.catalina.valves.AccessLogValve"...` => Add `maxDays="90"`
- `/etc/tomcat9/logging.properties`: If you ever need a different setting than 90, you also have to change it there
- `/etc/logrotate.d/tomcat9`: There are default settings for catalina.out, but you should disable them e.g. by commenting all lines in this file with a `#` so that there are no conflicts with the tomcat settings.
