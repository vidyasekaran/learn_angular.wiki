# Complete code for below is found in 

https://github.com/vidyasekaran/password_generator.git

Property Binding Syntax
-----------------------
          
<input [value]="password"></button>

value - Name of the property we want to set on this element.

"password" - Name of the property in our class to put here. Evaluated as code!!!


Event Binding syntax
--------------------

<button (click) ="onButtonClick()" ></button>

click - Name of the event we want to watch for
onButtonClick - What to do when the button gets clicked. Evaluted as code!


Print plain information
-----------------------

{{password}}


### Add Event to checkbox and textbox - use reactive forms


To add change event for checkbox you need use reactive forms

app.module.ts
--------------

import  ReactiveFormsModule and add it in imports array also
import { ReactiveFormsModule } from '@angular/forms';


app.component.ts
----------------

import { FormControl } from '@angular/forms';
useLetter = new FormControl(false);


app.component.html
------------------

**For Checkbox**

<div>
  <label >Use Letters </label>
  <input type="checkbox" [formControl]="useLetter"/>
</div>

**For Textbox**

useLength = new FormControl("");  --> app.component.ts

<input (input) = "onChangeLength()" type="text" [formControl]="useLength"/>  --> app.component.html


Lets Use Reactive Forms for above code
--------------------------------------

Refer : https://www.youtube.com/watch?v=8k4ctDmVn7w

Lets add validation to our code
--------------------------------

https://www.youtube.com/watch?v=44PZFXaUa0U



Make below changes
-------------------

**app.module.ts**
--------------

import  ReactiveFormsModule and add it in imports array also
import { ReactiveFormsModule } from '@angular/forms';


**app.component.ts**
----------------

import {FormGroup, FormControl, FormControlName} from '@angular/forms'


loginForm=new FormGroup({

    user: new FormControl(''),
    password: new FormControl(''),
})

loginUser()
{
   console.warn(this.loginForm);
}


**app.component.html**
------------------

<form [formGroup]="loginForm" (ngSubmit)="loginUser">

    <div>
    	<input type="text" placeholder="enter name" formControlName="user">
    </div>

    <div>
    	<input type="password" placeholder="enter password" formControlName="password">
    </div>

    <div>
        <button> Login </button>
    </div>






What we Learnt :
----------------


1. How to react to events

	  <button (click)="onButtonClick()">Generate</button>

          onButtonClick(){
   	     this.password='My password';
  	  }


2. How to set properties on elements

      <input [value]="password"/>



3. Print plain information.

Ex:   {{password}}

      {{getName()}}

