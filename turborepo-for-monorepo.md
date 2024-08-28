# workspace by pnpm

```sh
$ mkdir my-project
$ cd my-project
$ pnpm init
$ corepack enable
$ corepack use pnpm@8.10.0
$ touch pnpm-workspace.yaml
```

```yaml
packages:
  - "packages/*"
  - "apps/*"
```

```sh
$ mkdir apps
$ cd apps
$ pnpx create-next-app@latest
$ cd ..
```

## add workspace

```sh
$ mkdir packages
$ mkdir packages/my-utils
$ cd packages/my-utils
$ pnpm --filter my-utils add typescript -D
$ pnpm --filter my-utils exec tsc --init
```

my-utils/tsconfig.json
```json
"declaration": true,
"outDir": "./dist",
"include": ["src/**/*"]
```

my-utils/package.json
```json
// "private": true,
"main": "dist/index.js",
"types": "dist/index.d.ts",
"script": {
  "build": "tsc"
}
```

```sh
$ pnpm --filter my-utils build
```

apps/my-app/package.json
```json
"dependencies": {
  "my-utils": "workspace:*"
}
```

```sh
$ pnpm install
```

apps/my-app/index.ts
```ts
import myFun from 'my-utils'
```

```sh
$ pnpm --filter my-app dev
```

# using turbo

## Set up a new Turborepo monorepo projectcreate-turbo:

```sh
$ npx create-turbo@latest
```

## Manualy set up Turborepo monorepo project

```sh
$ pnpm add turbo -D -w
$ pnpm exec turbo gen workspace --name my-utils
  (select packages)
  (name packages/my-utils)
  (default dependencies)
```

turbo.json
```json
{
  "$schema": "https://turbo.build/schema.json",
  "pipeline": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": [".next/**", "!.next/cache/**", "dist/**"]
    },
    "dev": {
      "cache": false,
	  "persistent": true
    }
  }
}
```

```json
{
  "$schema": "https://turbo.build/schema.json",
  "pipeline": {
    "my-app#build": {
      "dependsOn": ["^build"],
      "outputs": [".next/**", "!.next/cache/**"]
    },
    "my-app#dev": {
      "cache": false,
  	  "persistent": true
    },
	"my-utils#build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**"]
    },
  }
}
```

apps/my-app/turbo.json.  

packages/my-utils/turbo.json. 

## command

```sh
$ pnpm exec turbo build --filter=my-utils
$ pnpm exec turbo build # all
$ pnpm exec turbo dev --filter=my-app
$ pnpm exec turbo dev
```