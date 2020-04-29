# Create the heroes component
```
ng generate component heroes
```

1. three metadata properties:

- selector— the component's CSS element selector
- templateUrl— the location of the component's template file.
- styleUrls— the location of the component's private CSS styles.

2. ngOnInit()
**It's a good place to put initialization logic.**

## Add a hero property
Modify `heroes.component.ts`

```
hero = 'Windstorm';
```

## Show the hero

Modify `heroes.component.html`
```
{{hero}}
```
# Show the HeroesComponent view
Modify `src/app/app.component.html`

```
<h1>{{title}}</h1>
<app-heroes></app-heroes>
```
# Create a Hero interface 
1. Add `src/app/hero.ts`
```
export interface Hero {
  id: number;
  name: string;
}
```
2. modify `src/app/heroes/heroes.component.ts`
```
import { Component, OnInit } from '@angular/core';
import { Hero } from '../hero';

@Component({
  selector: 'app-heroes',
  templateUrl: './heroes.component.html',
  styleUrls: ['./heroes.component.css']
})
export class HeroesComponent implements OnInit {
  hero: Hero = {
    id: 1,
    name: 'Windstorm'
  };

  constructor() { }

  ngOnInit() {
  }

}
```

# Show the hero object
Modify `heroes.component.html `
```
<h2>{{hero.name}} Details</h2>
<div><span>id: </span>{{hero.id}}</div>
<div><span>name: </span>{{hero.name}}</div>
```

# Format with the UppercasePipe
Modify `src/app/heroes/heroes.component.html`

```
<h2>{{hero.name | uppercase}} Details</h2>
```

# Edit the hero
Modify `src/app/heroes/heroes.component.html`

```
<div>
  <label>name:
    <input [(ngModel)]="hero.name" placeholder="name"/>
  </label>
</div>
```

# AppModule
Angular needs to know how the pieces of your application fit together and what other files and libraries the app requires. This information is called **metadata**.

Two place to add metadata
- @Component decorators
- @NgModule decorators

## Import FormsModule
Modify `app.module.ts `
```
import { FormsModule } from '@angular/forms'; // <-- NgModel lives here
imports: [
  BrowserModule,
  FormsModule
],
```
## Declare HeroesComponent
Modify `app.module.ts `
```
import { HeroesComponent } from './heroes/heroes.component';
declarations: [
  AppComponent,
  HeroesComponent
],
```

# [Final code review](https://angular.io/tutorial/toh-pt1#final-code-review)