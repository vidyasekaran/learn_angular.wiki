Angular project  ( learning from [Testy Codeiz] (https://www.youtube.com/@TestyCodiez))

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

11. Add routes in app-routing.module.ts

const routes: Routes = [
  {path:'',component:HomeComponent}
];

12.  


 


