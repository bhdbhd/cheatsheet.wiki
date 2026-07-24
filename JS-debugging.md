Four placements worth knowing:

1. After destructuring or extraction

```const match = line.match(fnPattern);
console.log('match:', match);```

Shows you whether it's null or an array, and what's in each slot.

2. First line inside a loop body

```for (const item of data) {
  console.log('item:', item);```

Runs once per iteration. Noisy, but it shows you the actual shape rather than the shape you assumed. This would have shown you item.q and item.expect immediately.

3. Before and after a transformation

```console.log('before:', start);
while (...) { start--; }
console.log('after:', start);```

Proves whether the loop did anything at all.

4. Inside a callback, to see what it's being handed

```const index = results.findIndex((r) => {
   console.log('comparing', r.source, 'to', item.expect.source);```

Two variants worth remembering:

`console.log(JSON.stringify(x))` — shows whitespace and quotes, essential for strings
`console.dir(x, { depth: null })` — full nested objects, no truncation