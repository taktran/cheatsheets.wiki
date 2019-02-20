[Jest](https://jestjs.io/docs/en/getting-started)

## Misc

Disabling console.log

    jest.spyOn(console, 'error').mockImplementation();

[Show console logs](https://github.com/facebook/jest/issues/2441#issuecomment-450779803)

    jest --verbose=false

## Mocks

```
const mockSomething = jest.fn();
```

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

    expect(console.error).toBeCalledWith(expect.stringContaining('Some error'));
    // or
    expect(console.error.mock.calls[0][0]).toMatch('Some error');
    

## Cheatsheets

* https://github.com/sapegin/jest-cheat-sheet