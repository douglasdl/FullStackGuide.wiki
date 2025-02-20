# Server

## Choose one Package Manager:
| Package Manager               | Install                  | Add/Update a Dependency   | Upgrade           | Run                       | Uninstall                                               | Dynamic Package Execution |
|-------------------------------|--------------------------|---------------------------|-------------------|---------------------------|---------------------------------------------------------|---------------------------|
| [Yarn](https://yarnpkg.com/)  | yarn yarn install        | yarn add                  | yarn up           | yarn <cmd> yarn run <cmd> | yarn remove                                             | yarn dlx                  |
| [npm](https://docs.npmjs.com) | npm intall npm i npm add | npm install npm i npm add | npm update npm up | npm run <cmd>             | npm uninstall npm unlink npm remove npm rm npm r npm un | npx                       |
| [pNpm](https://pnpm.io/)      | pnpm install pnpm i      | pnpm add <pkg>            | pnpm up           | pnpm <cmd>                | pnpm remove pnpm rm pnpm uninstall pnpm un              | pnpm dlx                  |
| [bun](https://bun.sh/)        | bun install              | bun add <pkg>             | bun update        | bun run <cmd>             | bun remove                                              | bunx --bun                |

## Create the project
Check installed [Node.js version](https://nodejs.org/en/about/previous-releases):
```sh
nvm ls
```

Install the Node LTS:
```sh
nvm install 18
# or
nvm install 20
# or 
nvm install 22
```


Use Node LTS:
```sh
nvm use 18
# or
nvm use 20
# or
nvm use 22
```

Set Default Node Version:
```sh
nvm alias default v20
```

Create the project "package.json" file:
```sh
npm init -y
```


### Choose one Transpiler
- [nodemon](https://nodemon.io/)
- [ts-node](https://typestrong.org/ts-node/)
- [tsx](https://tsx.is/)

### Choose one Compiler
- [tsc](https://github.com/basarat/tsc#readme): deprecated
- [tsup-node](https://tsup.egoist.dev/)

### Choose one Framework:

| HTTP Server                       | MVC                             | Full-Stack MVC                      | REST API                         |
|-----------------------------------|---------------------------------|-------------------------------------|----------------------------------|
| [Express](https://expressjs.com/) | [Sails](https://sailsjs.com/)   | [Meteor](https://www.meteor.com/)   | [Nest](https://nestjs.com/)      |
| [Fastify](https://fastify.dev/)   | [Strapi](https://strapi.io/)    | [Feathers](https://feathersjs.com/) | [Loopback](https://loopback.io/) |
| [Koa](https://koajs.com/)         | [Adonis](https://adonisjs.com/) | -                                   | [Restify](http://restify.com/)   |
| [Hapi](https://hapi.dev/)         | [Ember](https://emberjs.com/)   | -                                   | -                                |

### Choose one ORM:
* [Prisma](https://www.prisma.io/)
* [Apollo](https://www.prisma.io/apollo)
* [AWS AppSync]()
* [Hasura]()
* [TypeORM]() 
* [Mongoose]()
* [Sequelize]()
* [Zscaler]()
* [Dome9]()

### Choose one Database:
* SQL (mySQL, Maria DB, SQLite, PostgreSQL)
* No SQL (Mongo DB, redis)

Install dependencies:
```sh
npm install express
npm install cors
npm install @prisma/client
npm install zod
npm install ioredis
npm install ip
npm install uuid
npm install fastify
```

Install development dependencies:
```sh
npm install typescript -D
npm install @types/express -D
npm install @types/cors -D
npm install ts-node-dev -D
npm install tsx -D
npm install tsup -D
npm install prisma -D
npm install @types/node -D
npm install @types/uuid -D
```

```sh
npx prisma init
npx prisma init -h
npx prisma init --datasource-provider SQLite
npx prisma migrate dev
npx prisma studio
```

Create the tsconfig.json file:
```sh
npx tsc --init
```

## Folders structure

* prisma
  * migrations
  * prisma.db
  * schema.prisma
* src
  * @types
    * express
      * index.d.ts
  * database
  * middlewares
  * modules
  * routes
    * index.ts
    * xxx.routes.ts
    * yyy.routes.ts
  * server.ts
* .env
* .gitignore
* package.json
* README.md
* tsconfig.json


# [Nest.js](https://docs.nestjs.com/)

## Create the Project (Select npm):
```sh
npm i -g @nestjs/cli
nest new project-name
# or
nest new project-name --strict
```

Start the Server:
```sh
npm run start:dev
```

### API Tests Tools
- [Insominia](https://insomnia.rest/download)
- [Postman](https://www.postman.com/)
- [Hoppscotch](https://hoppscotch.io/)

### Clouds
| Cloud                                                              | IaaS |
|--------------------------------------------------------------------|------|
| [Amazon Web Services - AWS](https://aws.amazon.com)                | ●    |
| [Docker](https://www.docker.com/products/build-cloud/)             |      |
| [Google Cloud Platform - GCP](https://cloud.google.com/)           |      |
| [Microsoft Azure](https://azure.microsoft.com)                     |      |
| [Digital Ocean](https://www.digitalocean.com/)                     |      |
| [Fly.io](https://fly.io/)                                          |      |
| [CloudFlare](https://www.cloudflare.com/)                          |      |
| [Alibaba Cloud](https://www.alibabacloud.com/)                     |      |
| [IBM Cloud](https://www.ibm.com/cloud)                             |      |
| [Salesforce Cloud](https://www.salesforce.com/sales/cloud/)        |      |
| [Tencent Cloud](https://www.tencentcloud.com/)                     |      |
| [Oracle Cloud Infrastructure - OCI](https://www.oracle.com/cloud/) |      |
| [Huawei Cloud](https://www.huaweicloud.com/intl/en-us/)            |      |
| [Dell Technologies Cloud](https://www.dell.com/en-uk/dt/cloud/)    |      |
| [Cisco Cloud Solutions](https://www.cisco.com/)                    |      |
| [Rackspace](https://www.rackspace.com/)                            |      |