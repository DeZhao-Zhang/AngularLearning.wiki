# create a initial application
`ng new angular-tour-of-heroes`

# serve the application
```
cd angular-tour-of-heroes
ng serve --open
```

# Make changes to the application

1. app.component.ts— the component class code, written in TypeScript.
```
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'Tour of Heroes';
}
```
2. app.component.html— the component template, written in HTML.
```
<h1>{{title}}</h1>
```
3. app.component.css— the component's private CSS styles.
```
/* Application-wide Styles */
h1 {
  color: #369;
  font-family: Arial, Helvetica, sans-serif;
  font-size: 250%;
}
h2, h3 {
  color: #444;
  font-family: Arial, Helvetica, sans-serif;
  font-weight: lighter;
}
body {
  margin: 2em;
}
body, input[type="text"], button {
  color: #333;
  font-family: Cambria, Georgia;
}
/* everywhere else */
* {
  font-family: Arial, Helvetica, sans-serif;
}
```
