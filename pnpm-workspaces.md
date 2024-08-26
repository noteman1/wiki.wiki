# install pnpm

```bash
$ npm i pnpm@8.10.0 -g
```

# create project

```bash
$ mkdir my-project
$ cd my-project
$ corepack enable
$ pnpm init
$ corepack use pnpm@8.10.0
$ mkdir packages
$ mkdir packages/my-package
$ cd packages/my-package
$ pnpm init
$ cd ...
$ touch pnpm-workspace.yaml
```

```yaml
packages:
  - "packages/*"
```

```bash
$ pnpm --filter my-package add dayjs
$ pnpm --filter my-package start
```

my-package/package.json 
```json
  "dependencies": {
    "other-package": "workspace:*"
  }
```

```bash
$ pnpm i
```

# recursive exec
```bash
$ pnpm -r run start
$ pnpm -r --include-workspace-root run start
$ pnpm -r list
```