[jq](https://stedolan.github.io/jq/)

## Convert to string

```
$ cat tmp/tako-test.json | jq -r '. | "\(.repository): \(.resource)"'
Financial-Times/tako: ["probot-app","heroku-app"]
```

where `tmp/tako-test.json` is:

```
{
  "type": "resource",
  "repository": "Financial-Times/tako",
  "resource": [
    "probot-app",
    "heroku-app"
  ]
}
```

Notes:

* format is `'. | "[template-string]"'`
* `\` escapes special characters in the template string
* `-r` is to get raw output (so it doesn't escape quotation marks)


## Arrays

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

To wrap that in an array

```
jq '[.repositories[] | { name: .name }]'
```

outputs

```
[
  {
    "name": "something"
  },
  {
    "name": "something2"
  }
]
```

## Usages

Find text search results from GitHub

    curl -H "Authorization: token $GITHUB_PERSONAL_ACCESS_TOKEN" \
         -H "Accept: application/vnd.github.v3.text-match+json, application/vnd.github.mercy-preview" \
         "https://api.github.com/search/code?q=<query-string>" \
      | jq ".items[] | { name: .repository.name, path: .path, fragment: .text_matches[].fragment }"

where `<query-string>` is the GitHub search query. To explicitly filter, you can also add `select(.text_matches[].fragment | test("<query-string>"))` to match complete results

Get JSON raw output (instead of string encoded), use `--raw-output`