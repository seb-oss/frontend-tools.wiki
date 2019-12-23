This utility inserts a class into the body tag to disable overflow to avoid background scrolling.

### Example
```typescript
toggleBodyOverflow(true);
console.log(document.body.classList.contains("overflow-hidden"));
```
### Output
```console
true
```
### Properties
| Param | Type | Description |
|------ | ---- | ----------- |
| toggle | boolean | to toggle class `overflow-hidden`<sup>1</sup> in document.body |

### Footnotes
1. It inserts the class `overflow-hidden` which is a **bootstrap** class. **If you are not using bootstrap, please make sure that the class is defined with `overflow: hidden;`**