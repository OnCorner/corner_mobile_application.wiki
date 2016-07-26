# Style Guide

[ReactJS Styleguide](https://github.com/airbnb/javascript)

# Git Flow

**Always be in your branch unless you are pushing to production!**

## Development Git Flow
`git checkout my_branch` (most likely jae or con for now)

**Develop**

`git status` --make sure you acknowledge your changes

`git add .` --add all of your changes

`git commit -m "my descriptive message"` --always commit the changes with a message

`git push origin my_branch` --push to your branch

`git push origin my_branch:dev` --if you are ready, push your changes to dev


## Production Git Flow

**Make sure dev is up to date and fully functioning**

`git checkout master`

`git pull origin dev` --always **PULL** dev into master.  Never push dev into master

**Resolve merge conflicts**

`git push origin master` --push the pulled changes to master

**Create production bundle

`webpack -p`

`git status` --make sure the bundle was created

`git add .` --add the bundle etc.

`git commit -m "pushing to prodution"`

`git push origin master`

`git push heroku master`

# Running React Native in iOS

`npm install`

`react-native run-ios`