[Jest](https://jestjs.io/docs/en/getting-started)

## Misc

Disabling console.log

    jest.spyOn(console, 'error').mockImplementation();

[Show console logs](https://github.com/facebook/jest/issues/2441#issuecomment-450779803)

    jest --verbose=false

## Tests for throwing errors

```
it('some test', async () => {
  await expect(Promise.reject('error!')).rejects.toEqual('error!');

  await expect(Promise.reject(new Error('error!'))).rejects.toThrow('error!');
});
```

https://repl.it/@taktran/jest-toThrowError-with-async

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