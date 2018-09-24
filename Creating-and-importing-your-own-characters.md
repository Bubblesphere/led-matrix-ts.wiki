You can import your own characters via a `.json` file using the `pathCharacters` parameter when calling the constructor of `LedMatrix`. Check out `src/demos/alphabet` for more details


**Schema**
```json
{
  "characters": [
    {
      "patterns": string,
      "output": bit[],
      "width": number
    }
  ]
}
```

**Example**
```json
{
  "characters": [
    {
      "patterns": ["a"],
      "output": [ 0, 0, 1, 0, 0,
                  0, 1, 0, 1, 0,
                  0, 1, 0, 1, 0,
                  0, 1, 0, 1, 0,
                  1, 0, 0, 0, 1,
                  1, 1, 1, 1, 1,
                  1, 0, 0, 0, 1,
                  1, 0, 0, 0, 1],
      "width": 5
    }
  ]
}
```

```ts
const ledMatrix = new LedMatrix({
  pathCharacters: "path-to-json.json",
  input: "a"
});

ledMatrix.init();
```