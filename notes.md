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
## this

Arrow functions have no this of their own, so read() returned undefined. Writing read() { return this.label; } as a short method fixes it.

## Objects and JSON (Task 2)

1. G2 and G3 look similar. Why did only G3 change the original object?
2. Why is F2 undefined, and how would you fix it?
3. When is ?? better than || ?
4. Which error name did JSON.parse produce for single-quoted text?
5. localStorage can only keep text. How do JSON.stringify and JSON.parse solve this?