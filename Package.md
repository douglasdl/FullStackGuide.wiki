1. Initialize our project:
```sh
npm init
```

2. Install the components dependencies:
```sh
npm i react typescript @types/react
```

3. Create this estruture in the root of the project:
```sh
.
├── src
│   ├── components
|   │   ├── Button
|   |   │   ├── Button.tsx
|   |   │   └── index.ts
|   │   └── index.ts
│   └── index.ts
├── package.json
└── package-lock.json
```

3.1 Create the file (src/components/Button/Button.tsx):
```sh
import React from "react";

export interface ButtonProps {
  label: string;
}

const Button = (props: ButtonProps) => {
  return <button>{props.label}</button>;
};

export default Button;
```

3.2 Create the file (src/components/Button/index.ts):
```sh
export { default } from "./Button";
```

3.3 Create the file (src/components/index.ts):
```sh
export { default as Button } from "./Button";
```

3.4 Create the file (src/index.ts):
```sh
export * from './components';
```

4. Create the "tsconfig.json" file to add Typescript:
```sh
npx tsc --init
```

5. Update the "tsconfig.json" file:
```json
{
  "compilerOptions": {
    // Default
    "target": "es5", 
    "esModuleInterop": true, 
    "forceConsistentCasingInFileNames": true,
    "strict": true, 
    "skipLibCheck": true,

    // Added
    "jsx": "react", 
    "module": "ESNext",  
    "declaration": true,
    "declarationDir": "types",
    "sourceMap": true,
    "outDir": "dist",
    "moduleResolution": "node",
    "allowSyntheticDefaultImports": true,
    "emitDeclarationOnly": true,
  }
}
```

6. Add Rollup dependencies (similar to [webpack](https://webpack.js.org/) to bundling individual JavaScript modules into a single source that a browser is better able to understand):
```sh
npm i rollup @rollup/plugin-node-resolve @rollup/plugin-typescript @rollup/plugin-commonjs rollup-plugin-dts -D
```

7. Create the "rollup.config.js" file and add this contents:
```sh
import resolve from "@rollup/plugin-node-resolve";
import commonjs from "@rollup/plugin-commonjs";
import typescript from "@rollup/plugin-typescript";
import dts from "rollup-plugin-dts";

const packageJson = require("./package.json");

export default [
  {
    input: "src/index.ts",
    output: [
      {
        file: packageJson.main,
        format: "cjs",
        sourcemap: true,
      },
      {
        file: packageJson.module,
        format: "esm",
        sourcemap: true,
      },
    ],
    plugins: [
      resolve(),
      commonjs(),
      typescript({ tsconfig: "./tsconfig.json" }),
    ],
  },
  {
    input: "dist/esm/types/index.d.ts",
    output: [{ file: "dist/index.d.ts", format: "esm" }],
    plugins: [dts()],
  },
];
```

8. Add "main" and "module" values in the "package.json" file:
```json
{
  "name": "template-react-component-library",
  "version": "0.0.1",
  "description": "A simple template for a custom React component library",
  "scripts": {
    "rollup": "rollup -c"
  },
  "author": "Douglas Dias Leal",
  "license": "ISC",
  "devDependencies": {
    "@rollup/plugin-commonjs": "^21.0.1",
    "@rollup/plugin-node-resolve": "^13.0.6",
    "@rollup/plugin-typescript": "^8.3.0",
    "@types/react": "^17.0.34",
    "react": "^17.0.2",
    "rollup": "^2.60.0",
    "rollup-plugin-dts": "^4.0.1",
    "typescript": "^4.4.4"
  },
  "main": "dist/cjs/index.js",
  "module": "dist/esm/index.js",
  "files": [
    "dist"
  ],
  "types": "dist/index.d.ts"
}
```

9. Confirm the project estructure:
```sh
.
├── src
│   ├── components
|   │   ├── Button
|   |   │   ├── Button.tsx
|   |   │   └── index.ts
|   │   └── index.ts
│   └── index.ts
├── package.json
├── package-lock.json
├── tsconfig.json
└── rollup.config.js
```

10. Build the Library (the rollup project will be created in the folder "dist"):
```sh
npm run rollup
```

11. Turn you project in a git repository:
```sh
git init
```

12. Create the ".gitignore" file and add this contents:
```sh
dist
node_modules
```

13. Apdate the "name" and add the "publishConfig" in the "package.json" file:
```json
{
  "name": "@douglasdl/segmentsdisplay",
  "publishConfig": {
    "registry": "https://npm.pkg.github.com/douglasdl"
  },
  ...  
}
```

14. Create a Github personal access token [here](https://github.com/settings/tokens):

14.1 Click Generate new token (Classic).

14.2 Set name in the Note field.

14.3 Set the expiration date.

14.4 Check the "write:packages".

15. Create the file ".npmrc" in the home directory (Mac/Linux -> ~/.npmrc or Windows -> C:\Users\{WINDOWS_USERNAME}):
```sh
registry=https://registry.npmjs.org/
@douglasdl:registry=https://npm.pkg.github.com/
//npm.pkg.github.com/:_authToken=GITHUB_AUTH_TOKEN
```

16. Publish the library:
```sh
npm publish
// or
npm publish --access=public
```