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
   copy is a new object made by the spread, but same is just a second name for the same object, so changing same.obtained changed record too.
2. Why is F2 undefined, and how would you fix it?
   An arrow function has no own this, so this.label does not refer to the broken object. Use a short method: read() { return this.label; }
3. When is ?? better than || ?
   ?? is better when 0, "" or false are real values, because it only replaces null or undefined. || replaces every falsy value.
4. Which error name did JSON.parse produce for single-quoted text?
   SyntaxError.
5. localStorage can only keep text. How do JSON.stringify and JSON.parse solve this?
   JSON.stringify turns an object into text to store. JSON.parse turns the text back into an object.

## Sorting

Without the copy, sort rearranged my real records array, so records[0].id was no longer 1. A change in the view changed the data, which is why visibleRecords sorts [...records].

## Validation

The ^ and $ anchors make the pattern match the whole value. Without ^, 123CIT331 was accepted because the pattern only needed to find CIT331 somewhere inside the text.

## Storage and security

1. The hostile record did not appear because loadRecords checks every stored item with isValidRecord, and its course name failed the course rule, so it was thrown away.
2. Two defences protected the page: validating the data when it is loaded, and using textContent, which shows text as text and never runs it as HTML.
3. Client-side validation can be bypassed, because users can edit localStorage, change the code in DevTools or send requests directly. A server (or any code that receives the data) must check it again.