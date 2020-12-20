### Welcome to the 1-831pawdyguard-Rescue-Frontend wiki!

@angular/cli

Software Setup and Versions we use for the dev environment 

use sudo on Mac OS for right permissions

**npm**  => 6.14.8

(sudo) npm cache clean -f

npm install npm@latest -g

npm -v


**nodes.js**  => 12.19.9

n stable

node -v


npm install -g @angular/cli


**CSS Framework angular material**

ng add @angular/material

this brings in all the components from the site https://material.angular.io/
It also asked for a choice for prebuilt theme name - I chose Indigo/Pink but we may wish to vote on that. these can be previewed at https://material.angular.io?theme=indigo-pink (other color options are there as well)
it set up global Angular Material typography styles
it set up browser animations for Angular Material
this updated the following files for me: src/app/app.module.ts, angular.json, src/index.html, src/styles.css


npm install @angular/flex-layout --save

npm install @ngmodule/material-carousel