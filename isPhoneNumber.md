This utility checks if a **phone number** is valid. It validates numbers to be

- [X] At least 4 digits long
- [X] Not exceeding 15 digits

### Example
```typescript
const result = isPhoneNumber(06449561629);
console.log(result); // true
```
### Properties
| Param | Type | Description |
|------ | ---- | ----------- |
| value | string \| number | string or number to be checked if it's a valid email |