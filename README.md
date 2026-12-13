# github-testing

### Purpose
To play with creating branches, PR's and other stuffs

### Observation
- Direct Commit to Main branch updates the code directly and no PR's created.
- Added as collaborator gives direct access to the code repository

### DO's
- Update setting to Create ruleset for protecting main branch.
- Always create feature branches from other account, update code, commit changes, push it repo & create PR
- To get latest code switch to main branch and perform

```
git switch main
git pull origin main
git switch feature/your-branch
git rebase main     
```

### Forking
- Helpful for non-collaboraters and open source contributors

### Useful commands
- For checkout 

```
github checkout -b feature/branch-name
```

- To delete remote branch
```
git push origin --delete feature/update-docs
```

- To delete local branch
```
git branch -D feature/update-docs
```
