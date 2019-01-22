[jq](https://stedolan.github.io/jq/)

Get all values in an array

```
jq '.repositories[] | { name: .name }'
```

eg,

```
{
  "repositories": [
    { "name": "something", "hello": 1 },
    { "name": "something2", "hello": 2 }
  ]
}
```

becomes

```
{
  "name": "something"
}
{
  "name": "something2"
}
```
