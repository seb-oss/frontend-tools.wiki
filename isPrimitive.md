This utility checks if a value is of primitive type (`string`, `number`, or `boolean`).

### Example
```typescript
console.log(isPrimitive("hello world"); // true
console.log(isPrimitive(["hello world"]); // false
```
### Properties
| Param | Type | Description |
|------ | ---- | ----------- |
| value | any | The value that needs to be checked |