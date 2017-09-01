# Documentation

Use the scripts to display information from data dictionary and navigate around in a similar way like in linux shell.

Script invocation
```
system@XE SYSTEM> @lstab <schema> <object>
```
Look at the code snippet above. You are logger on to Oracle instance "XE" as a user "system" and you current schema is "SYSTEM".
Most of the scripts accept one or two parameters:
- <schema> - schema name
- <object> - any object name, e.i. table name, trigger name ..
You can use SQL wildcards in name - characters % and _

Invocation with one parameter:
```
system@XE SYSTEM> @lstab <object>
```
In this case the script list tables (objects) in the current schema (here it is SYSTEM).