<details>
<summary>github</summary>
<div markdown="1">

---

```bash
# for with git
(add github repository - boilerplate)

nvm use 14.17.5
nest new boilerplate
cd boilerplate
.nvmrc (node 현재 버전 - 14.17.5) 


(git config --local user.name ~ )
(git config --local user.email ~ )
(git remote add origin githublink ~ )
(git fetch origin)
(git checkout main)
(git pull origin main --allow-unrelated-histories)
git push origin main ~
```

</div>
</details>

---

### start - new nest project

```bash
# for just local
nvm use 14.17.5

# npm i -g @nestjs/cli
nest new boilerplate
cd boilerplate
# ---
.nvmrc (node 현재 버전 - 14.17.5) 
nvm use
```

### prisma - setting
```bash
npm install prisma --save-dev
npx prisma init
# npm install @prisma/client # may be installed db-push

npm install -D dotenv-cli
# add script 
"start:dev:local": "dotenv -e ./dotenv/local.env -- nest start --watch",
"generate": "prisma generate --schema ./prisma/schema.prisma",
"db-push:local": "dotenv -e ./dotenv/local.env -- prisma db push",
"test:local": "dotenv -e ./dotenv/local.env -- jest --detectOpenHandles --forceExit --runInBand",

# # /dotenv/local.env
# SCHEMA_NAME = 'localschema'
# DATABASE_URL="postgresql://tosswebauto:tosswebauto@localhost:5432/tosswebauto?schema=${SCHEMA_NAME}"
# 

# # # # # #
# README.md 
# //setup 
# docker run --name tosswebauto -e POSTGRES_USER=tosswebauto -e POSTGRES_PASSWORD=tosswebauto -e POSTGRES_DB=tosswebauto -p 5432:5432 -d postgres:11.9
# #
# // start
# npm install
# npm run db-push:local
# npm run start
# # # # #
# // test 
# npm run test:local
# # #  


# https://www.prisma.io/nestjs
```




