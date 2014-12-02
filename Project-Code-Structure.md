#Manshar Code Structure

Frontend and backend are completely seperated to give you a better chance at contributing to the project if you're familiar with just one technology or if you want to contribute to one of them without wanting to deal with the other.

Here's the current  structure of the project:
```
Manshar Repo
│
├── backend/ 
│   ├── app/
│   │   ├── controllers/api/v1/
│   │   │   ├── home_controller.rb
│   │   │   ├── article_controller.rb
│   │   │   ├── user_controller.rb
│   │   ├── models/api/v1
│   │   ├── views/api/v1
│   │   │   ├── articles/
│   │   │   │   ├── show.rabl
│   │   │   │   ├── index.rabl
│   │   │   │   ├── ...
│
├── web-client/
│   ├── index.html
│   ├── app.js
│   ├── app.css
│   ├── scripts/
│   │   ├── controllers/
│   │   │   ├── homeController.js
│   │   │   ├── articleController.js
│   │   │   ├── editArticleController.js
│   │   │   ├── profileController.js
│   │   ├── services/
│   │   │   ├── articleService.js
│   │   │   ├── userService.js
│   │   │   ├── ...
│   │   ├── directives/
│   │   │   ├── mansharCover.js
│   │   ├── views/
│   │   │   ├── articles/
│   │   │   │   ├── show.html
│   │   │   │   ├── edit.html
│   │   │   ├── ...
│   │   ├── app.js
```