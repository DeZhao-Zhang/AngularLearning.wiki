In this page, you'll expand the Tour of Heroes app to display a list of heroes, and allow users to select a hero and display the hero's details.

# Create mock heroes

Create a file called `mock-heroes.ts` in the src/app/ folder. 
```
import { Hero } from './hero';

export const HEROES: Hero[] = [
  { id: 11, name: 'Dr Nice' },
  { id: 12, name: 'Narco' },
  { id: 13, name: 'Bombasto' },
  { id: 14, name: 'Celeritas' },
  { id: 15, name: 'Magneta' },
  { id: 16, name: 'RubberMan' },
  { id: 17, name: 'Dynama' },
  { id: 18, name: 'Dr IQ' },
  { id: 19, name: 'Magma' },
  { id: 20, name: 'Tornado' }
];
```
# Displaying heroes
## Modify component class code
```
import { HEROES } from '../mock-heroes';
export class HeroesComponent implements OnInit {

  heroes = HEROES;
}
```
## Modify the component template
```
<h2>My Heroes</h2>
<ul class="heroes">
  <li *ngFor="let hero of heroes">
    <span class="badge">{{hero.id}}</span> {{hero.name}}
  </li>
</ul>
```
## Modify the component's private CSS styles
**see the Final code review**

# Master/Detail
## Add a click event binding
Modify `heroes.component.html`

```
<li *ngFor="let hero of heroes" (click)="onSelect(hero)">
```
## Add the click event handler
Modify `src/app/heroes/heroes.component.ts`
```
selectedHero: Hero;
onSelect(hero: Hero): void {
  this.selectedHero = hero;
}
```
## Add a details section
Modify `heroes.component.html`
```
<div *ngIf="selectedHero">
  <h2>{{selectedHero.name | uppercase}} Details</h2>
  <div><span>id: </span>{{selectedHero.id}}</div>
  <div>
    <label>name:
      <input [(ngModel)]="selectedHero.name" placeholder="name"/>
    </label>
  </div>

</div>
```

**Hide empty details with `*ngIf`**

## Style the selected hero
**Using angular class binding.**

Modify `heroes.component.html `
```
<li *ngFor="let hero of heroes"
  [class.selected]="hero === selectedHero"
  (click)="onSelect(hero)">
  <span class="badge">{{hero.id}}</span> {{hero.name}}
</li>
```


# [Final code review](https://angular.io/tutorial/toh-pt2#final-code-review)

# Summary
1. `*ngFor`
2. `*ngIf `
3. class binding
4. click event binding and handler