This utility deep clones an object. To use it, pass an object.

### Example
```typescript
const object = { property1: "test", property2: 123 };
const result = deepCopy(object);
console.log(object);
```
### Output
```console
Object { property1: "test", property2: 123 }
```
### Properties
| Param | Type | Description |
|------ | ---- | ----------- |
| deepCopy| object| any complex object |