This utility compares two dates and return true if the both dates are equal without considering the time.

### Example
```typescript
const date1 = new Date("May 6, 1952");
const date2 = new Date("May 6, 1952");
const result = isSameDate(date1, date2);
console.log(result);
```
### Output
```console
true
```
### Properties
| Param | Type | Description |
|------ | ---- | ----------- |
| firstDate | Date | First date |
| secondDate | Date | Second date to be compared against |