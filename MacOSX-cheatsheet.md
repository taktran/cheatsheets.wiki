## Homebrew

Switch to a different version: `brew switch` eg,

```
/u/l/L/Formula(master)$ ls -la /usr/local/Cellar/mongodb
total 0
drwxr-xr-x   4 ttt  wheel   136 27 Jun 20:00 .
drwxr-xr-x  41 ttt  wheel  1394 27 Jun 19:30 ..
drwxr-xr-x  10 ttt  wheel   340 27 Jun 20:00 2.2.3-x86_64
drwxr-xr-x  10 ttt  wheel   340 27 Jun 19:30 2.4.4-x86_64
/u/l/L/Formula(master)$ brew switch mongodb 2.4.4-x86_64
Cleaning /usr/local/Cellar/mongodb/2.2.3-x86_64
Cleaning /usr/local/Cellar/mongodb/2.4.4-x86_64
14 links created for /usr/local/Cellar/mongodb/2.4.4-x86_64
```

[Installing older version of homebrew formulas](https://gist.github.com/czarneckid/1536207)