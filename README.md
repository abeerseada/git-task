### Step 1: Repository Setup

```sh
git init                              # initialize git repository
git branch -m main                    # rename master branch 
git checkout -b development           # create and switch to development branch
echo "hi" > f1                        # create f1
git add f1
git commit -m "f1 added to development"
git checkout main                     # switch to main branch
git merge development                 # merge development into main
```
---
### Step 2: Feature Branch

```sh
git checkout development
git checkout -b login-feature         # create and switch to new feature branch
echo "Implement the login functionality" >> f1 # Add 'Implement the login functionality' in f1 
# Commit and push changes to the feature branch
git add f1  
git commit -m "login feature added to f1" 
git remote add origin https://github.com/abeerseada/git-task1.git
git push origin login-feature 
```
---
### Step 3: Merge Conflict
f1:  
``` 
h (conflict)
Implement the login functionality
```
```sh
git add f1 
git commit -m "conflict problem"
git checkout development
git merge login-feature 
```
![Description](https://github.com/abeerseada/git-task1/photos/1.png)
![Description](https://github.com/abeerseada/git-task1/photos/2.png)

---
### Step 4: Merge Feature
```sh
#Delete the feature branch after merging
git branch -d login-feature 
# Deleted branch login-feature (was d8b6ca6).
```
