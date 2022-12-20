# WebSite Design using bootstrap

You can create different sections with in html body and in each section you can have various part of the page.

# 1. Top Section of the page which has a **navbar **and **menu ** items 

<section id="navbar">
            <nav class="navbar navbar-expand-lg navbar-light">

            a. Inside this nav we can have Ordered list <ul> with multiple <li>

            </nav>

</section>

2. Second comes the banner section where we have a banner with container fluid and a row with 2 columns each occupies col-md-6 
   1st column have text and 2nd column have image

<section id="banner">
		<div class="container-fluid" id="banner-container">
			<div class="row" id="banner-row">
			<div class="col-md-6" id="banner-col">
                        <h3>
				BEST PROFESSIONAL WEBSITE DESIGN
				SOFTWARE DEVELOPMENT COMPANY
				</h3>

                <div class="col-md-6" id="banner-col2">
				<img
				class="img-responsive rounded mx-auto d-block"
				src="images/gfg.png"
				alt=""
				/>
			</div>

3. Second comes the services section with container fluid and a row with 3 columns each occupies col-md-4 

   each column have an image and text in header h3 and p tag.

   <div class="container-fluid" id="service-container">
			<div class="row" id="banner-row">
			<div class="col-md-4" id="service-col1">
				<img
				src="images/gfg.png"
				class="img-fluid rounded mx-auto d-block"
				alt="..."
				/>



4. 3rd comes About us section with container fluid and a row with 2 columns each occupies col-md-6

 
5. 4th comes product section with container fluid and a row with 2 columns each occupies col-md-6


6. then comes social section with container fluid and a row with 3 columns each occupies col-md-4 each column have an image.

7. Last comes the footer with container fluid and a row with 3 columns each occupies col-md-4 

-----------------
the css for these are


# BootStrap classes
-------------------

Reference : https://getbootstrap.com/docs/5.0/components/navbar/

* Navbars require a wrapping .navbar with .navbar-expand{-sm|-md|-lg|-xl|-xxl} for responsive collapsing and [color scheme] 
  (https://getbootstrap.com/docs/5.0/components/navbar/#color-schemes) classes.

* Navbars and their contents are fluid by default. Change the [container](https://getbootstrap.com/docs/5.0/components/navbar/#containers)
  to limit their horizontal width in different ways.

* Use our [spacing](https://getbootstrap.com/docs/5.0/utilities/spacing/) and [flex](https://getbootstrap.com/docs/5.0/utilities/flex/) 
  utility classes for controlling spacing and alignment within navbars.

Horizontal centering

Additionally, Bootstrap also includes an .mx-auto class for horizontally centering fixed-width block level content—that is, content that has display: block and a width set—by setting the horizontal margins to auto.

<div class="d-flex p-2 bd-highlight">I'm a flexbox container!</div>



https://www.w3schools.com/bootstrap/default.asp

Design a simple page -

jumbotron  - 

<div class="jumbotron text-center">
  <h1>My First Bootstrap Page</h1>
  <p>Resize this responsive page to see the effect!</p> 
</div>
  
<div class="container">
  <div class="row">
    <div class="col-sm-4">
      <h3>Column 1</h3>
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit...</p>
      <p>Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris...</p>
    </div>
    <div class="col-sm-4">
      <h3>Column 2</h3>
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit...</p>
      <p>Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris...</p>
    </div>
    <div class="col-sm-4">
      <h3>Column 3</h3>        
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit...</p>
      <p>Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris...</p>
    </div>
  </div>
</div>


# Containers

Bootstrap also requires a containing element to wrap site contents.

There are two container classes to choose from:

The .container class provides a responsive fixed width container
The .container-fluid class provides a full width container, spanning the entire width of the viewport


# BootStrap Grid Basis

Bootstrap's grid system allows up to 12 columns across the page. If you do not want to use all 12 columns individually, you can group the columns together to create wider columns:


<div class="row">
    <div class="col-sm-4" style="background-color:lavender;">.col-sm-4</div>
    <div class="col-sm-4" style="background-color:lavenderblush;">.col-sm-4</div>
    <div class="col-sm-4" style="background-color:lavender;">.col-sm-4</div>
  </div>

# Grid Classes

The Bootstrap grid system has four classes:

xs (for phones - screens less than 768px wide)

sm (for tablets - screens equal to or greater than 768px wide)

md (for small laptops - screens equal to or greater than 992px wide)

lg (for laptops and desktops - screens equal to or greater than 1200px wide)

The classes above can be combined to create more dynamic and flexible layouts.

First; create a row (<div class="row">). Then, add the desired number of columns (tags with appropriate .col-*-* classes). 
Note that numbers in .col-*-* should always add up to 12 for each row.


Two Unequal Columns

<div class="row">
  <div class="col-sm-4">.col-sm-4</div>
  <div class="col-sm-8">.col-sm-8</div>
</div>


