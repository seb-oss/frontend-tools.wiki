# Welcome to the frontend-tools wiki!

This is a library of front-end utilities that can be used in any project regardless of the library/framework used (e.g. React, Angular). It's all written in [Typescript](https://www.typescriptlang.org/) utilizing its powerful type checking.

### Install
```terminal
npm install @sebgroup/frontend-tools
```

### Basic usage
```typescript
import { deepCopy } from "@sebgroup/fronted-tools/deepCopy";

const myObj = { a: 1, b: "two", c: new Date() }
const newObj = deepCopy(myObj);

```