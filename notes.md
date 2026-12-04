## Predictions (Task 1)

| Line | My prediction | Actual |
|------|---------------|--------|
| C1 | 101 | 101 |
| C2 | 102 | 102 |
| C3 | 1 | 1 |
| C4 | true | true |
| C5 | false | false |
| Order of D1 to D5 | D1, D2, D3, D5, D4 | D1, D2, D3, D5, D4 |

## Hoisting

Error: Uncaught ReferenceError: Cannot access 'isPass' before initialization

A function declaration is hoisted, so it can be called before it is written. A const arrow function cannot be used until its line has run.