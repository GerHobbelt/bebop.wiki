Suppose you have a little TypeScript project set up with `npm`.

```sh
mkdir bebop-example
cd bebop-example
npm init -y
npm install -D typescript
npm install @types/node
tsc --init --target esnext
```

Add the Bebop runtime as a dependency and the Bebop compiler as a dev dependency:

```sh
npm install bebop
npm install --save-dev bebop-tools
```

Write a schema, and compile it into TypeScript:

```sh
echo 'message Musician { 1-> string name; 2 -> uint16 age; }' > musician.bop

```
Open your package.json and add a task to the `"scripts"` field:
```json
...
"scripts": {
    "compile-bebop": "bebopc --files musician.bop --ts schemas.ts"
}
...
```
Or even better, add a [bebop.json](https://github.com/RainwayApp/bebop/wiki/bebop.json-configuration) to configure your project. Then your script will look like this:
```json
...
"scripts": {
    "compile-bebop": "bebopc"
}
...
```
```sh
npm run compile-bebop
```

Write and run code using your schema:

```sh
echo 'import { IMusician, Musician } from "./schemas";' > index.ts
echo 'console.log(Musician.encode({ name: "Charlie", age: 28 }));' >> index.ts
tsc && node index.js
```

(Output:)

```
Uint8Array(20) [
   16,   0,  0,   0,  1,   7,   0,
    0,   0, 67, 104, 97, 114, 108,
  105, 101,  2,  28,  0,   0
]
```

**Warning:** To improve efficiency, bebop uses a shared serialization space, so encode will overwrite the last encoded data as the return is just a slice view into the internal buffer. This means you need to make copies using `new Uint8Array(MyType.encode(myObj))` if the resulting buffer needs to be long-lived.