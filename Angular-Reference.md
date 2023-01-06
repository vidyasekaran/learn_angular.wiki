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


Lets add validation to our code
--------------------------------

https://www.youtube.com/watch?v=44PZFXaUa0U


For adding validators inlude validator in import and formcontrol in  ts file


1. 

import {FormGroup, FormControl, Validator, Validators} from '@angular/forms'

2. 

  loginForm=new FormGroup({

    email: new FormControl('',[Validators.required, Validators.email]),
    password: new FormControl('',[Validators.required, Validators.minLength(8)]),
    })



3.  add  getters  -    

     get email()
    {
      return this.loginForm.get('email');
    }

    get password(){

      return this.loginForm.get('password');
    }


4.  add in app.component.html

     <form [formGroup]="loginForm" (ngSubmit)="loginUser()">
<div>
    <label>Enter Email id : </label>
	<input type="text" placeholder="enter email" formControlName="email">
    <span style="color: red;" *ngIf="email && email.invalid && email.touched"> This Email filed is not valid </span>
    <br>
    <br>
</div>


<div>
    <label>Enter Password : </label>
	<input type="password" placeholder="enter password" formControlName="password">
    <span style="color: red;" *ngIf="password && password.invalid && password.touched"> This Email filed is not valid </span>
</div>

<div>
    
      <button [disabled] ="!(length && (useLength.value && ( useLetter.value || useNumber.value || useSymbols.value)))" 
       (click)="onButtonClick()">Generate</button>

</div>
</form>


# Parent to Child Communication

### Child configuration

Please note you need to use same  attribute name  in  child (ts) - @ Input **item  **and in parent (html) <app-item-detail **[item]**="currentItem"></app-item-detail>

1. Configuring the child component in .ts  

import { Component,Input } from '@angular/core';

export class ItemDetailComponent {

@ Input item = '';

}

2. Next, in the child component template, add the following: 

<p>
  Today's item: {{item}}
</p>

# Configuring the parent component

1. Use the child's selector in src/app/app.component.html , as a directive within the parent component template

<app-item-detail [item]="currentItem"></app-item-detail>

2. In the parent component class, designate a value for **currentItem**

export class AppComponent {
  currentItem = 'Television';
}


# Child to Parent communication

https://angular.io/guide/inputs-outputs

### Child configuration

The child adds an item in parents .ts list and paren

newItemEvent - this name should be same in child @Output and parent <app-item-output (newItemEvent)="addItem($event)"></app-item-output>


1. Configuring the child's template

The following example features an <input> where a user can enter a value and click a <button> that raises an event. 
The EventEmitter then relays the data to the parent component.

<label for="item-input">Add an item:</label>
<input type="text" id="item-input" #newItem>
<button type="button" (click)="addNewItem(newItem.value)">Add to parent's list</button>


2.  Decorate a property with @Output() and a method  addNewItem.

   The following example newItemEvent @Output() has a type of EventEmitter, 
   which means it's an event.

   import { Output, EventEmitter } from '@angular/core';

   export class ItemOutputComponent {

   @Output() newItemEvent = new EventEmitter<string>();

    addNewItem(value: string) {
    this.newItemEvent.emit(value);
  }
}


### Configuring the parent component


ts

export class AppComponent {
  items = ['item1', 'item2', 'item3', 'item4'];

  addItem(newItem: string) {
    this.items.push(newItem);
  }
}

html

The event binding, (newItemEvent)='addItem($event)', connects the event in the child, newItemEvent, to the method in the parent, addItem().

<app-item-output (newItemEvent)="addItem($event)"></app-item-output>


<ul>
  <li *ngFor="let item of items">{{item}}</li>
</ul>
 

# Communicating with backend services using HTTP

1. import { HttpClientModule } from '@angular/common/http';

2. Add HttpClientModule in imports

3. In any service import and inject httpclient and rxjs and observables as its used by httpclient

import { Observable, throwError } from 'rxjs';

import { catchError, retry } from 'rxjs/operators';

import { HttpClient } from '@angular/common/http';

constructor(private http: HttpClient)

4. Use http get to fetch data

configUrl = 'assets/config.json';

getConfig() {
  return this.http.get<Config>(this.configUrl);
}

5. Because the service method returns an Observable of configuration data, 
the component subscribes to the method's return value. The subscription 
callback performs minimal post-processing. It copies the data fields 
into the component's config object, which is data-bound in the component 
template for display.

showConfig() {
  this.configService.getConfig()
    .subscribe((data: Config) => this.config = {
        heroesUrl: data.heroesUrl,
        textfile:  data.textfile,
        date: data.date,
    });
}


Invoke WikiPedia Service reference
---------------------------------

https://www.angularjswiki.com/httpclient/get/




 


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


# Structural Directives

Used to conditionally show or hide a html component. Directives are little bit of extra attributes inside our html templates 3 types are there 

2 are structural directives - changing structure of template   *ngIf ="" 
      
     atribute directives  - changing the properties of html element it gets applied to   ex:  <label appStrikeThrough><input type="checkbox" /> Use Letters </label>


       


usage : <div class="box" *ngIf="password">  -- goes inside .ts file and checks the password attribute to see if a value is present or not  
           <label>Your password</label>        if a value is present it is true if not it is false.
           <input class="input" [value]="password" />
        </div>

# Whenever we want to capture the event triggered in html element we need to use $event.target.value

'<div class="field">
   <input class="input" (input) ="onInput($event.target.value)" />
</div>'

