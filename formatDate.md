This utility reformats any date string to any desired format. To use it, pass a `Date` object or string, input format and output format. If date passed is not valid, the function will return `null`.

### Example
```typescript
const date = "22/12/2019";
const result = formatDate(date, "dd/mm/yyyy", "yyyy-mm-dd");
console.log(result);
```
### Output
```console
"2019-12-22"
```
### Properties
| Param | Type | Description |
|------ | ---- | ----------- |
| date| Date \| string | The date object or string to be formatted |
| inputFormat | string | The format of the date needs to be reformatted.<sup>1</sup> |
| outputFormat | string | The format that the date is going to be formatted to. |
| locale | moment.LocaleSpecifier | date locale |

### Footnotes
1. Having an input format is critial to insure accuracy. Eg, passing `01-10-2019` might be interpreted as `Jan 10` or `Oct 01` based on locale