Done: add component (data, no styles);
* ng generate component YOURCOMPONENTNAME
* Table example:  https://material.angular.io/components/table/overview
* Can't bind to 'dataSource' since it isn't a known property of 'table'.
* import { MatTableModule } from '@angular/material';
     * Imports MatTableModule;
     * npm install --save @angular/material
     * @angular/material is not underlined with error;
* Test node_modules/@angular/material/tree/typings/padding.d.ts:8:36 - error TS2307: Cannot find module '@angular/cdk/tree'.
     * npm install --save @angular/cdk
     * ng build



Styles For Client App:
Styles:
* ERROR in node_modules/@angular/material/bottom-sheet/typings/bottom-sheet-animations.d.ts:8:42 - error TS2307: Cannot find module '@angular/animations'.
     * npm install --save @angular/animations
     * Install once again if there were issues
     * Ng Build
     * Ng serve
     * https://material.angular.io/guide/theming
     * Refused to apply style from 'http://localhost:4200/node_modules/@angular/material/prebuilt-themes/indigo-pink.css' because its MIME type ('text/html') is not a supported stylesheet MIME type, and strict MIME checking is enabled.
     * sass angular theme
     * Angular.json
     * "styles": [ "src/styles.sass"],
     * Open styles.sass and add 
     * @import '~@angular/material/prebuilt-themes/deeppurple-amber.css'
     * No semicolon;
Client APP sass works as expected;
