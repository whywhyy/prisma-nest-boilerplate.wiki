<details>
<summary>github</summary>
<div markdown="1">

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