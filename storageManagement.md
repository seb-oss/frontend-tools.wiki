This utility helps to manage storage. To use it, construct a new `StorageManagement` with one of the StorageManagementType `LOCAL | SESSION | COOKIE`. 
> This utility consists of 8 methods:
> - [setItem](#method-setitem)
>   - [Example](#example)
>   - [Properties](#properties)
> - [getItem](#method-getitem)
>   - [Example](#example-1)
>   - [Properties](#properties-1)
> - [removeItem](#method-removeitem)
>   - [Example](#example-2)
>   - [Properties](#properties-2)
> - [clear](#method-clear)
>   - [Example](#example-4)
> - [keys](#method-keys)
>   - [Example](#example-5)
> - [key](#method-key)
>   - [Example](#example-6)
>   - [Properties](#properties-4)
> - [length](#getter-method-length)
>   - [Example](#example-7)
## Method: setItem
To set desired item to storage
### Example
```typescript
// to set item to storage
const storageManagement: StorageManagement= new StorageManagement();
storageManagement.setItem("key", "value")
console.log(storageManagement.getItem("key")); // "value"
```

### Properties
| Param | Type | Description |
|------ | ---- | ----------- |
| key   | string | key of item to be set |
| value | any  | value to be set to storage |

## Method: getItem
To get item with specific key from storage. If key is invalid or not found in storage, **null** will be returned.
### Example
```typescript
// to get item from storage
const storageManagement: StorageManagement= new StorageManagement();
console.log(storageManagement.getItem("key")); // "value"
```

### Properties
| Param | Type | Description |
|------ | ---- | ----------- |
| key   | string | key of item to be retrieved |

## Method: removeItem
To remove item with specific key from storage. If key is invalid or not found in cookie, `false` will be returned.
### Example
```typescript
// to remove item from storage
const storageManagement: StorageManagement= new StorageManagement();
console.log(storageManagement.removeItem("key")); // true
```

### Properties
| Param | Type | Description |
|------ | ---- | ----------- |
| key   | string | key of item to be retrieved |

## Method: clear
To clear storage.
### Example
```typescript
// to clear storage
const storageManagement: StorageManagement= new StorageManagement("COOKIE");
storageManagement.clear();
console.log(document.cookie); // "key=; max-age=-1"
```

## Method: keys
To retrieve list of keys in storage.
### Example
```typescript
// to retrieve list of keys from storage
const storageManagement: StorageManagement= new StorageManagement("SESSION");
console.log(storageManagement.keys()); // ["sessionKey1", "sessionKey2"]
```

## Method: key
To retrieve key at certain index from storage. Method will return `undefined` if invalid index passed.
 
### Example
```typescript
// to retrieve specific key from storage
const storageManagement: StorageManagement= new StorageManagement();
console.log(storageManagement.key(0)); // "key"
```

### Properties
| Param | Type | Description |
|------ | ---- | ----------- |
| index| number| index of key in storage |

## Getter Method: length
To length of list of keys in storage.
### Example
```typescript
// to retrieve list of keys from storage
const storageManagement: StorageManagement= new StorageManagement();
console.log(storageManagement.length); // 1
```