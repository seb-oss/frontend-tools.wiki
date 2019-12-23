This utility inserts values into a string.

### Example
```typescript
const result = stringInsert("this is a @stationery@.", { stationery: "pencil" });
console.log(result);
```
### Output
```console
this is a pencil.
```
### Properties
| Param | Type | Description |
|------ | ---- | ----------- |
| str | string | The string that contains the variables |
| params | `{ [key: string]: string \| number \| boolean }` | The params to insert into the string message |
| symbol | string | Optional param - Default: `@`. The symbol to look for to insert the params in the string message |