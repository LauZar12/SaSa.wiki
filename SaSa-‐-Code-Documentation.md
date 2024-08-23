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
		- **sections** - footer, hero section, copyright, landingpage, etc.
		- **App.jsx** - archivo App que engloba los componentes que se usan, y rutas tambien
		- **index.css** - estilos globales, se importa tailwind
		- **main.jsx** - main file, que se conecta con el archivo principal index.html, importo App
	 - index.html - archivo principal


- **server** 
	- **models** - modelado de datos
	- **controllers** -  controladores, intermediarios entre models y rutas
	- **routes** - rutas que se van a renderizar en el front
	- **server.js** - archivo principal del servidor, corre el servidor
	- **.env** - variables de entorno

> folders y archivos adicionales:
> node_modules - librerias de node
> package.json - json con la info general del proyecto, dependencias, scripts, etc.


## Libraries

### Server

Made with Node.js and the server framework Express.

- **body-parser**: for sending http post requests.
- **cors**: The Cross-Origin Resource Sharing standard works by adding new HTTP headers that let servers describe which origins are permitted to read that information from a web browser.
- **express**: backend server framework, makes routing easy.
- **nodemon**: resets the server, every time there is a change.
- **dotenv**: environment variables management.

> queda faltando para manejar las queries de dynamodb.
> https://github.com/dynamodb-toolbox/dynamodb-toolbox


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
