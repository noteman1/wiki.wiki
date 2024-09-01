# install

```sh
$ npm install  -D cypress @types/cypress
```
# add script command in package.json

package.json
```json
"script": {
  "cypress": "npx cypress open"
}
```

tsconfig.json
```json
{
  "compilerOptions": {
    "target": "es5",
    "lib": ["es5", "dom"],
    "types": ["cypress", "node"],
    "strict": true
  },
  "include": ["**/*.ts"]
}
```
	