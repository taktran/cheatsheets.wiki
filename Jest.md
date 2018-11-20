[Jest](https://jestjs.io/docs/en/getting-started)

## Misc

Disabling console.log

    jest.spyOn(console, 'error').mockImplementation();

## Mocks

Put mocks with the code in the `__mocks__` folder alongside the code

eg,

```
├── models
│   ├── __mocks__
│   │   └── user.js
│   └── user.js
```

## Cheatsheets

* https://github.com/sapegin/jest-cheat-sheet