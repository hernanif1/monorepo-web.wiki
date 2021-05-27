
## Monorepo web app

This structure is a suggestion when one needs to manage:
- multiple projects with same ui (admin, site, landpage)
- or one app that can be divided in multiple react apps as an admin (user/dashboard/...) if this app is huge and it doesn't matter the refresh between pages


#### Install local libs in one project:
```sh
$ cd customer
$ yarn add file:./../components
```

#### Open each project folder to focus only in one project
```
|
|_ customer -> drag'n drop this folder into IDEA
|_ planner  -> or this folder
|_ shared -> or this folder
   |_ helper -> or this folder
   |_ components -> or this folder
```