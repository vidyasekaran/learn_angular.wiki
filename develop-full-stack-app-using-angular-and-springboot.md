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

2. Creating a TypeScript Employee model to hold response (ng g class employee).

3. Create employee list component (ng g c employee-list) - which creates a employee-list component and also update app.module.ts file.

inside We have 4 file  

employee-list.component.css - private css which is applicable only for  employee-list component and applied to  employee-list.component.html
employee-list.component.ts -  Anotated with @Component decorater which process the data and process data this component has 3 attributes

@Component({
  selector: 'app-employee-list',  (this **selector **we use as a **custom html** which can be used from **app.component.html** which is replaced in runtime by **templateUrl** and applies **styleUrls**
  templateUrl: './employee-list.component.html',
  styleUrls: ['./employee-list.component.css']
})

NOTE : we can add <app-employee-list>   in   app.component.html which loads index.html and also app-employee-list.component.html. We can 
show list of employee using this  app-employee-list but we have fetch and process data in app-employee-list.ts and then access the employee list
in app-employee-list.html.

employee-list.component.html - employee-list components template file 
employee-list.component.spec.ts - test class which have test cases.

4. Create a employee service >  ng g s employee creates a employee service which is annotated with @Injectable  meaning we can use it anywhere

5. In app.module.ts  include   HttpClientModule import array and also import it from import {HttpClientModule} from '@angular/common/http';

6. Inject the HttpClient in  EmployeeService.ts and instantiate constructor and also write a getEmployeeList as below.

   import { HttpClient } from '@angular/common/http';

   EmployeeService {

  constructor(private httpClient : HttpClient) { }

     getEmployeeList() : Observable<Employee[]>
  {

    this.httpClient.get<Employee[]>(`${this.baseURL}`);
  }


7. Invoke getEmployeeList  from EmployeeListComponent like below hower you need to initialize **employees **object else you get error.

employees : Employee[] =[
    {id:0,firstName:'',lastName:'',emailId:''}
  ]

8. Configure routing and navigation (Start from  Spring Boot CRUD Full Stack App - 12 - Routing and Navigation in Angular App)


# Manually configure routing

3 files to be touched to add routing app-routing.module.ts, app.module.ts and app.component.html

app-routing.module.ts - add 2 paths in Routes employees and empty redirect

app.module.ts  - take class name AppRoutingModule from app-routing.module.ts and add it in imports of app.module.ts

app.component.html - include  <router-outlet></router-outlet> in it.


1. include <base href="/" > in index.html

2. In app-routing.module.ts inside @NgModule we need to include below

define route where each route is a definition of javscript object.

2 properties string , component : which specifies what component our application
needs to display for this particular 'employees' path

import { RouterModule, Routes } from '@angular/router';

const routes: Routes = [{

/* 2 properties string , component : which specifies what component our application
needs to display for this particular 'employees' path */

{path:'employees', component: EmployeeListComponent},
{path: ' ', redirectTo: 'employees', pathMatch:'full'}
}];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})


3. Include AppRoutingModule  in app.module.ts

imports: [
    BrowserModule,
    AppRoutingModule,
    HttpClientModule
  ],

4. add custom tag in app.component.html

<router-outlet></router-outlet>


# Configure Navigation - when we click on a record it should show some details

To route to any page you need to add below steps Refer : CreateEmployeeComponent


1. import { Router } from '@angular/router';
2. load it in constructor constructor(private employeeService : EmployeeService, private router : Router){
3. write a method

gotoEmployeeList(){
    this.router.navigate(['/employees']);
  }

4. invoke the above method to go /employees 

Make sure the path is configured in app-routing-module.ts

const routes: Routes = [
  
  {path: 'employees', component : EmployeeListComponent},

  {path: ' ', redirectTo: 'employees', pathMatch:'full'},

  {path: 'create-employee', component : CreateEmployeeComponent}
];

From html if you want to go to specific route refer : app.component.html

<li class = "nav-item">
            <a routerLink="create-employee" routerLinkActive="active" class="nav-link" >Add Employee</a>
        </li>


Make sure app.routing.module.ts should have create-employee

const routes: Routes = [
  
  {path: 'employees', component : EmployeeListComponent},

  {path: ' ', redirectTo: 'employees', pathMatch:'full'},

  {path: 'create-employee', component : CreateEmployeeComponent}
];

# Create update Employee component

ng g c update-employee 

# How to get id from particular route refer update-employee.component.ts

1. inject activated route in constructor (Activated route is used to read value from the URL)

constructor(private employeeService : EmployeeService, private route : ActivatedRoute,private router: Router){

  }

2. use ActivatedRoute  to get id like  this.route.snapshot.params['id']

ngOnInit(): void {

    this.id = this.route.snapshot.params['id'];
   this.employeeService.getEmployeeById(this.id);
  }

3. Add routes in app-routing.module.ts

{path: 'update-employee', component : UpdateEmployeeComponent}

4. Write a method  updateEmployee in employeeService

updateEmployee(id:number, employee:Employee) : Observable<Object>{

    return this.httpClient.put(`${this.baseURL}/${id}`,employee);
  }


5. Also create update-employee.component.html where we have a submit button when clicked inivokes  **onSubmit  **in  update-employee.component.ts
   it invokes this.employeeService.updateEmployee defined in step 4 this updateEmployee which invokes http://localhost:8080/api/v1/employees/id as it
matches the app-routing.module.ts path and it updates the database and return the employee updated ({path: 'update-employee/:id', component: UpdateEmployeeComponent}) after which update-employee.component.ts. onSubmit next statement invokes this.goToEmployeeList(); and shows all the record including this updated record.

<form (ngSubmit) = "onSubmit()">

 <button class = "btn btn-success" type ="submit">Submit</button>

  **onSubmit**(){
    this.employeeService.updateEmployee(this.id, this.employee).subscribe( data =>{
      this.goToEmployeeList();
    }
    , error => console.log(error));
  }

  // you need to have a component to load only then you can use  navigate 
  //Also understand the browser url will change if you use navigate
  goToEmployeeList(){
    this.router.navigate(['/employees']);  // router is used to redirect or navigate control to other page.
  }

start from Angular 10 + Spring Boot CRUD Full Stack App - 20