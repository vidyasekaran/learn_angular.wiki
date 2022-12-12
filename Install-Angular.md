
# You will need to install nodejs  and angular cli - once done 

a. Install node from - https://nodejs.org/en/download/ ( i installed v18.12.1) 

b. Check its versions node node -v, npm -v 

c. To install angular cli - npm install -g @angular/cli


d. To remove and reinstall angular cli

npm uninstall -g @angular/cli 
npm install -g @angular/cli

Use below to check it angular cli version :

ng version | ng v and got below versions for cli, node and npm package managers versions.

Angular CLI: 15.0.3
Node: 18.12.1
Package Manager: npm 8.19.2
OS: win32 x64

### 3 Ways to configure bootstrap in angular project

https://stackoverflow.com/questions/72492693/angular-error-you-need-to-specify-a-command-before-moving-on-use-help-to

e. for more details on angular cli commands refer - https://angular.io/cli

f. now install bootstrap > npm install bootstrap --save  (go angular.js in angular project see an entry of bootstrap here) or you can
also add bootstrap in  **styles.css** --> @import  "~bootstrap/dist/css/bootstrap.min.css"

g. once you install bootstrap it automatically add in bootstrap path in angular.json  under **styles** tag.

you can also add bootstrap 

 "styles": [
              "src/styles.css"
            ]

h. you can also install bootstrap by going to https://www.bootstrapcdn.com/ and copy the link in  **index.htm**l 

<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/css/bootstrap.min.css" integrity="sha384-rbsA2VBKQhggwzxH7pPCaAqO46MgnOM80zW1RWuH61DGLwZJEdK2Kadq2F9CUG65" crossorigin="anonymous">

i.  