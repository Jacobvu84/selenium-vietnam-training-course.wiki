Delete the `.git` folder:

`git rm -rf .git`

Now, re-initialize the repository:
```
git init
git remote add origin https://github.com/vuthelinh/selenium-vietnam-training-course.git
git remote -v
```
Add all the files and commit the changes:
```
git add --all
git commit -am "Initial commit"
```
Force push update to the master branch of our project repository:

`git push -f origin master`