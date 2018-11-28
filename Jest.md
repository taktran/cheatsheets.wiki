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

Spy on

    jest.spyOn(console, 'error')
      .mockImplementation() // Ignores implementation
      .mockName('console.error');

Check arguments

    expect(console.error.mock.calls[0][0]).toMatch('Some error');
    

## Cheatsheets

* https://github.com/sapegin/jest-cheat-sheet