This utility sets hour, minute, second and millisecond of a `Date` object to **zero**. To use it, pass a `Date` object. If variable passed is not a valid `Date` object, a default **TODAY's** date will be assigned.

### Example
```typescript
const date = new Date("December 17, 1995 03:24:00");
const result = clearTime(date);
console.log(result.toLocaleString());
```
### Output
```console
"12/17/1995, 12:00:00 AM"
```
### Properties
| Param | Type | Description |
|------ | ---- | ----------- |
| date| Date | The date object to be set to midnight |