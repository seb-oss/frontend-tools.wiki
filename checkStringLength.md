This helper function takes a string, compare and validate whether it has fall within a certain range length-wise. Given the min and max lengths, the function returns true if the length is greater than the min and lessthan equal the max, false otherwise.

### Example
```typescript
const str = "stringLength"
const result1 = checkStringLength(str, 3, 6);
console.log(result1);

const result12 = checkStringLength(str, 3, 10);
console.log(result2);
```
### Output
```console
false
true
```
### Properties
| Param | Type | Description |
|------ | ---- | ----------- |
| str | string | The string object or variable whose length is to be validated |
| min | number | The min length of the string |
| max | number | The max length of the string |