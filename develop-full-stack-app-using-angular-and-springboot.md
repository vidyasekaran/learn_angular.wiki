Followed below youtube channel javaguides Angular 10 + Spring Boot CRUD Full Stack App  its git 

https://github.com/RameshMF/Angular-10-Spring-Boot-CRUD-Full-Stack-App


1. Create angular project - ng new angular-frontendv1

2. once created install bootstrp - cd into angular-frontendv1 > npm install bootstrap --save

3. in styles.css insert - @import "~bootstrap/dist/css/bootstrap.min.css";

4. ng serve -o  and then check nodes_module to see if bootstrap is downloaded.

### Angular project structure

**package.json has -  **

a. project name

b. scripts to build, test

c. dependencies

so when we run npm install node js will use package.json download and install all these dependencies  its in  - angular_frontendv1/node_modules

**tsconfig.json**  - its typescript related it converts  typescript to javascript so that browser will understand.

**node_modules **- created when we create angular app and when we do  npm install it refers package.json and download and store all dependencies here.

**src** - all dev goes here, within src 

**src/main.ts** - entry for angular 

**src/index.html** - single page app so we have only one index.html  which contain   <app-root></app-root>  this tag refers app.component.ts (selector: 'app-root') and this selector app-root is get called from app.component.html 

**app.module.ts** - is the root module of our application atleast one root module is created but multiple is also possible, inside root module
we have root component **AppComponent ** (we need to mandatorily have 1 and optional many) and dependent module in imports and providers such as services and  appmodule also bootstrap and kick start AppComponent.

**polyfills** - takes care of browser compatibility 

**style.css** - we configure styles globally.

**test.ts** - for testing our app

**environment** folder - all environments and configuration goes inside this folder.

**assets** - contain static files such as images , css, js 

**src/app/app-routing.module.ts** - has routing detail of our angular application.


### Angular application flow

1. **main.ts** which bootstrap and kickstart --> **AppModule** (./app/app.module')  --> which in turn bootstrap and kickstart --> bootstrap: [AppComponent]  -> which has attribute   **title  ** which gets rendered in  app.component.html.


2. We are going to develop our application (angular-frontendv1) in which it has 4 components - CreateEmployee, EmployeeList, UpdateEmployee, EmployeeDetails component each represent a functionality and we also create a **Employee service ** in which we use HttpClient this Employee Service which (has common logic such as **employee login** ) which is used by any of the components. 

3. We create a typescript model class Employee to hold the response if we invoke and employee web service. 

3. In our application angular-frontendv1 we are going to use routing to route request. 

So we will create 4 components, a service and configure routing.

1. Add Bootstrap 4 in Angular App (angular-frontendv1 > npm install bootstrap --save and in styles.css insert - @import "~bootstrap/dist/css/bootstrap.min.css";).

2. 
