```diff
+ POST Create a new Project
```

This api route is used to create new project.
## Headers:


>Key: Content
| application/json

>Key: Content-Type
| application/x-www-form-urlencoded

>Key: Authorization
| {{Authorization}}
## [urlencoded] Body:

### title *text*


Le nom de votre projet
### description *text*


La descrption de votre projet
### author *text*


L'id de l'auteur du projet
### wanted_price *text*


Le prix voulu  
****

```diff
+ GET Get all projects
```

The api route for getting all projects (expect lag with big database [use projets/<page>] instead.)
## Headers:


>Key: Authorization
| {{Authorization}}  
****

```diff
+ GET Get projets with pagination
```

Get projets per page of 20 items.
## Headers:


>Key: Content
| application/json

>Key: Authorization
| {{Authorization}}

>Key: Content-Type
| {{Authorization}}  
****

```diff
+ GET Get Projet
```

Get the data of an project with is id.
## Headers:


>Key: Authorization
| {{Authorization}}  
****