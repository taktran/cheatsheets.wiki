## Bash -> Fish

### Environment variables

bash

```bash
export HELLO=world
```

fish

```bash
set -x HELLO world
```

### Combining

`&&` -> `; and`

eg, `ls; and pwd`

### Run script

bash

```bash
${SOME_PATH}/script.js
```

fish

```bash
eval "$SOME_PATH/script.js"
```
```bash
echo (heroku some_command)
```
```bash
curl https://something.com -H "Authorization: Bearer "(get-bearer-cmd)
# or
curl https://something.com -H "Authorization: Bearer "(get-bearer-cmd)""
```
