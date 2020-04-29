In this page, you'll moving the hero details into a separate, reusable HeroDetailComponent.

# Make the HeroDetailComponent

## generate hero-detail component 
```
ng generate component hero-detail
```

## Write the template

modify `src/app/hero-detail/hero-detail.component.html`

```
<div *ngIf="hero">

  <h2>{{hero.name | uppercase}} Details</h2>
  <div><span>id: </span>{{hero.id}}</div>
  <div>
    <label>name:
      <input [(ngModel)]="hero.name" placeholder="name"/>
    </label>
  </div>

</div>
```
## Add the @Input() hero property
**You used the @Input decorator to make the hero property available for binding by the external HeroesComponent.**
```
import { Hero } from '../hero';
import { Component, OnInit, Input } from '@angular/core';

@Input() hero: Hero;
```

# Show the HeroDetailComponent
## Update the HeroesComponent template
modify `heroes.component.html`

```
<app-hero-detail [hero]="selectedHero"></app-hero-detail>
```

# [What changed?](https://angular.io/tutorial/toh-pt3#what-changed)

# [Final code review](https://angular.io/tutorial/toh-pt3#final-code-review)

# Summary
1. Split up large components into smaller sub-components, each focused on a specific task or workflow.
2. property binding: give the parent HeroesComponent control over the child HeroDetailComponent.
3. @Input decorator: make the hero property available for binding by the external HeroesComponent.