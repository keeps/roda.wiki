### Too many open files

Sometimes in logs, you will see errors like:

```
RODA_HOME/logs/roda-wui.log:pt.gov.dgarq.roda.core.common.RODAClientException: Error connecting to Login service - Too many open files
RODA_HOME/logs/roda-wui.log:Caused by: java.net.SocketException: Too many open files
```

This can happen when server has a lot of files deployed. To see how many files server has open, get the PID of the process, and then run lsof | grep <PID> | wc. On many computers, the default maximum number of files that one process could open is low (e.g. 1024). 

To modify this limit, edit `/etc/security/limits.conf` adding the following:

```
* soft nofile 2048
* hard nofile 2048
```
This will allow process run by anyone to have 2048 files open. You will need to restart the computer for this changes to apply. You can also use the `ulimit` command to change it at runtime, but this command changes will not persist on the next boot.

### "HTTP Status 500" downloading RODA-IN

Sometimes when downloading RODA-IN from RODA-WUI Ingest > Submit menu the following error appears:

`HTTP Status 500 - Servlet execution threw an exception`

To solve this, restart tomcat using command `[RODA INSTALL DIR]roda/bin/tomcat restart`.

### "Authentication service unavailable" in RODA-WUI

Sometimes when accessing RODA-WUI a popup message appears with the following error:

```
Authentication service unavailable: 500 The call failed on the server; see server log for details
```

To solve this, restart tomcat using command `[RODA INSTALL DIR]roda/bin/tomcat restart`.
