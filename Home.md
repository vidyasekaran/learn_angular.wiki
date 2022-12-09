Angular project  ( learning from [Testy Codeiz] (https://www.youtube.com/@TestyCodiez)) 

--> Start from https://www.youtube.com/watch?v=TKN3Xoj7CEY&list=PLkRbQrkhCOKjQ-JGZfCu8kgx4jMll9qtJ&index=9 (Adding food details to card)

learn_angular\food\foodorder > 

1. Install npm in windows.
2. Created a folder D:\learn_angular\food then cd into it and install angular  cli by type  >  angular -g @angular/cli
3. Type in > code . to open the project in visual studio.
4. Open the project in browser by typing > ng s -o
5. Adding boot strap go to https://getbootstrap.com/docs/5.2/getting-started/introduction/  and refer Include Bootstrap’s CSS 
and JS and add link and script in the header and body respectively in the index.html   

add below link in the head section

 <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-rbsA2VBKQhggwzxH7pPCaAqO46MgnOM80zW1RWuH61DGLwZJEdK2Kadq2F9CUG65" crossorigin="anonymous">

add script in the body section

 <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/js/bootstrap.bundle.min.js" integrity="sha384-kenU1KFdBIe4zVF0s0G1M5b4hcpxyD9F7jL+jjXkk+Q2h455rYXK/7HAuoJl+0I4" crossorigin="anonymous"></script>

6. In app.component.html add class="text-center" in the h1 and check http://localhost:4200 to see if it works...
<h1 class="text-center"> Just a test to see if it works - hello</h1>


7. in styles.css you can add bootstrap styles 

*{
	box-sizing: border-box;
}

body{
	margin: 0;
	font-family: Arial, Helvetica, sans-serif;
	font-size: 18px;
}

8. Generate a component

ng g c header - execute this and it creates 4 files header.component.html, header.component.ts, header.compnent.css and header.component.spec.ts

9. Add this generated (header.component.html )  i.e   app-header  in app.component.html and run ng s -o and check localhost:4200 to see if it works.

   Added below html content  in header.component.html

<header>

	<div class="container">
	     	<a href="#" routerLink="/" class="logo"> TC Food Corner!</a>
		<nav>
		   <ul>
			<li> 
			    <a href="">Cart</a>
			</li>
		   </ul>
		</nav>
	</div>
</header>

10. Create another component home  > ng g c home

Router Configuration
---------------------

11. Add routes in app-routing.module.ts

const routes: Routes = [
  {path:'',component:HomeComponent}
];

12. Now add app.component.html, since we have added HomeComponent in app-routing.module.ts; home.component.html is loaded.

<router-outlet></router-outlet> 

13. Add images in assets folder D:\learn_angular\food\foodorder\src\assets\

14. create a service in folder structure services/food/food

ng g s services\food\food

15. In food service, services\food\food create a method that returns all strings

getAll() : string[]{

    return [
      '/assets/f1.jpg',
      '/assets/f2.jpg',
      '/assets/f3.jpg',
      '/assets/f4.jpg',
      '/assets/f5.jpg',
      '/assets/f6.jpg',
      '/assets/f7.jpg',
      '/assets/f8.jpg',
      '/assets/f9.jpg',
      '/assets/f10.jpg',
      '/assets/f11.jpg'
    ];

16. Inject Food service in home component home\home.component.ts constructor

    export class HomeComponent {

  foods:string[]=[];

  constructor(private fs:FoodService){

  }

  ngOnInit(): void{

    this.foods=this.fs.getAll();

  }

17. Iterate foods array loaded in HomeComponent  in the home.component.html  (Please note older version of *ngFor throws error so used new version
of *ngFor which has let i=index along with the syntax. 

<ul>
    <li *ngFor="let food of foods">

      <img src="{{food}}" alt="food images">
    </li>
  </ul>


18. add css style in /home/home.component.css

19. create a folder in app -  app/shared/models and create a class named food.ts  which will have below detail

export class Foods{
    id!:number;
    price!:number;
    name!:string;
    favorite:boolean = false;
    star!:number;
    tags?:string[];
    imageUrl!:string;
    cookTime!:string;
    origins!:string[];
}

20. Now modify food.service.ts  getAll to return shared/models/food.ts model instead of string array.

getAll() : Foods[]{

    return [
        {
          id: 1,
          name: 'Vegetable Pizza',
          price: 9,
          cookTime: '40-50',
          favorite: false,
          origins: ['Italy'],
          star: 4.0,
          imageUrl: '/assets/images/foods/f1.jpg',
          tags: [ 'FastFood', 'Pizza', 'Lunch'],
        },
 
21. Modify HomeComponent to return shared models Food instead of String array.

import { Foods } from './shared/models/food';

export class HomeComponent {

  foods:Foods[]=[];

  constructor(private fs:FoodService){

  }

  ngOnInit(): void{

    this.foods=this.fs.getAll();
    

  }

22. Modify home.component.html img src from  string to food.imageUrl attribute

`<ul>`

    `<li *ngFor="let food of foods" >`

`<a>`

    `<img src="{{food.imageUrl}}" alt="food images">`

`</a>`
      
    `</li>`

  `</ul>`
