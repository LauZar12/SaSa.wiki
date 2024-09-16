# Goal

The goal of this file is to provide the detailed information of the project in terms of code and structure. Allowing developers to easily understand and make changes to the project as the sprints go by. 


## Folder Structure

> client -> frontend structure, user interface visualization.

> server -> backend structure, server management and database interaction.

- **client** 
	- src
		- **assets** - images, static files
		- **components** - button, navbar, card, etc.
		- **constants** - links, descriptions
		- **sections** - footer, hero section, copyright, landing page, etc.
		- **App.jsx** - main file of the App, globalizes components and routes.
		- **index.css** - global styles, imports tailwind
		- **main.jsx** - main file, connects with index.html, imports App
	 - index.html - main file of the frontend

- **server** 
	- **models** - data modeling
	- **controllers** -  controllers, intermediaries between models and routes.
	- **routes** - api routes that the frontend will consume.
	- **server.js** - main server file, runs the server.
	- **.env** - environment variables.

- **database** 
	- **dbconfig.js** - file for configuring dynamodb with dynamoose

> folders and additional files:
> node_modules - node libraries
> package.json - json with the projects general information, dependencies, scripts, etc.


## Libraries

### Server

Made with Node.js and the server framework Express.

- **body-parser**: for sending http post requests.
- **cors**: The Cross-Origin Resource Sharing standard works by adding new HTTP headers that let servers describe which origins are permitted to read that information from a web browser.
- **express**: backend server framework, makes routing easy.
- **nodemon**: resets the server, every time there is a change.
- **dotenv**: environment variables management.
- **dynamoose**: for handling queries with dynamodb



### Client

Implemented with Vite (React)

Vite for its lightness and speed. Not to mention the HMR (Hot Module Replacement), which is very useful for frontend development, because of the automatic refresh of the components.

- **tailwind**: css framework
- **shadcn/ui**: style tailwind components
- **react redux**: optimizes performance, just by re-rendering components only when the data they need, has been changed.
- **axios**: fetch data from apis.

more missing...


### Database

Implemented with DynamoDB Single Table.
