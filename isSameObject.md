This utility compares two objects and return true if both objects are **equal**.

### Example
```typescript
const obj1= { a: "c" };
const obj2 = { a: "c" };
const result = isSameObject(obj1, obj2 );
console.log(result);
```
### Output
```console
true
```
### Properties
| Param | Type | Description |
|------ | ---- | ----------- |
| objectA | object | First object |
| objectB | object | Second object to be compared against |
| deep | boolean | Optional params. If object consists of multiple level attributes, please set to **true** |