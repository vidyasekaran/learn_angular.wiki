
# You will need to install nodejs  and angular cli - once done 

a. Install node from - https://nodejs.org/en/download/ ( i installed v19.2.0) 

b. Check its versions node node -v, npm -v 

c. To install angular cli - npm install -g @angular/cli


e. When i checked  version of ng i got below error

D:\learn_angular\FullStack\Angular-10-Spring-Boot-CRUD-Full-Stack-App\angular-frontend>ng --version
Node.js version v19.2.0 detected.
Odd numbered Node.js versions will not enter LTS status and should not be used for production. For more information, please see https://nodejs.org/en/about/releases/.
Error: You need to specify a command before moving on. Use '--help' to view the available commands.

f. I removed ng and reinstalled using 

npm uninstall -g @angular/cli 
npm install -g @angular/cli

Use below to check it angular cli version :

ng version | ng v and got below versions for cli, node and npm package managers versions.

Angular CLI: 15.0.3
Node: 19.2.0 (Unsupported)
Package Manager: npm 9.1.3
OS: win32 x64

### 3 Ways to configure bootstrap in angular project

https://stackoverflow.com/questions/72492693/angular-error-you-need-to-specify-a-command-before-moving-on-use-help-to

g. for more details on angular cli commands refer - https://angular.io/cli

h. now install bootstrap > npm install bootstrap --save  (go angular.js in angular project see an entry of bootstrap here) or you can
also add bootstrap in  **styles.css** --> @import  "~bootstrap/dist/css/bootstrap.min.css"

i. once you install bootstrap it automatically add in bootstrap path in angular.json  under **styles** tag.

you can also add bootstrap 

 "styles": [
              "src/styles.css"
            ]

j. you can also install bootstrap by going to https://www.bootstrapcdn.com/ and copy the link in  **index.htm**l 

<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/css/bootstrap.min.css" integrity="sha384-rbsA2VBKQhggwzxH7pPCaAqO46MgnOM80zW1RWuH61DGLwZJEdK2Kadq2F9CUG65" crossorigin="anonymous">

k.  