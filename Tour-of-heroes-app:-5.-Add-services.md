Components shouldn't fetch or save data directly. They should focus on presenting data and delegate data access to a service.

1. Inject in HeroService, which uses the service to send a message.
2. Inject in MessagesComponent, which displays that message, and also displays the ID when the user clicks a hero.
# HeroService
## Create the HeroService
1. create service
```
ng generate service hero
```
2. get hero data

modify `src/app/hero.service.ts`

```
import { Hero } from './hero';
import { HEROES } from './mock-heroes';

getHeroes(): Hero[] {
  return HEROES;
}
```

## Provide the HeroService
**When you provide the service at the root level, Angular creates a single, shared instance of service and injects into any class that asks for it.**
```
@Injectable({
  providedIn: 'root',
})
```
## Update HeroesComponent
modify `src/app/heroes/heroes.component.ts`

```
import { HeroService } from '../hero.service';

heroes: Hero[];

constructor(private heroService: HeroService) {}

getHeroes(): void {
  this.heroes = this.heroService.getHeroes();
}

ngOnInit() {
  this.getHeroes();
}
```

## Observable data
**change the server from synchronous to asynchronous**
1. Observable HeroService

modify `src/app/hero.service.ts`
```
import { Observable, of } from 'rxjs';

getHeroes(): Observable<Hero[]> {
  return of(HEROES);
}
```
2. Subscribe in HeroesComponent
modify `heroes.component.ts`
```
getHeroes(): void {
  this.heroService.getHeroes()
      .subscribe(heroes => this.heroes = heroes);
}
```

# Messages

- adding a MessagesComponent that displays app messages at the bottom of the screen
- creating an injectable, app-wide MessageService for sending messages to be displayed
- injecting MessageService into the HeroService
- displaying a message when HeroService fetches heroes successfully

## MessagesComponent
1. Create MessagesComponent
```
ng generate component messages
```
2. add to html

modify `src/app/app.component.html`

```
<h1>{{title}}</h1>
<app-heroes></app-heroes>
<app-messages></app-messages>
```

## MessageService

1. Create the MessageService
```
ng generate service message
```
2. modify MessageService: `src/app/message.service.ts`

```
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root',
})
export class MessageService {
  messages: string[] = [];

  add(message: string) {
    this.messages.push(message);
  }

  clear() {
    this.messages = [];
  }
}
```
## Connet with HeroService

1. Inject it into the HeroService

modify `src/app/hero.service.ts `
```
import { MessageService } from './message.service';

constructor(private messageService: MessageService) { }

```
2. Send a message from HeroService

modify `src/app/hero.service.ts `
```
getHeroes(): Observable<Hero[]> {
  // TODO: send the message _after_ fetching the heroes
  this.messageService.add('HeroService: fetched heroes');
  return of(HEROES);
}
```
## Display the message from HeroService

modify `src/app/messages/messages.component.ts`

```
import { MessageService } from '../message.service';
constructor(public messageService: MessageService) {}
```

modify `src/app/messages/messages.component.html`
```
<div *ngIf="messageService.messages.length">

  <h2>Messages</h2>
  <button class="clear"
          (click)="messageService.clear()">clear</button>
  <div *ngFor='let message of messageService.messages'> {{message}} </div>

</div>
```

## Add additional messages to messages service
**Each time you click a hero, a new message appears to record the selection.**

modify `src/app/heroes/heroes.component.ts`

```
import { MessageService } from '../message.service';

export class HeroesComponent implements OnInit {

  constructor(private heroService: HeroService, private messageService: MessageService) { }

  onSelect(hero: Hero): void {
    this.selectedHero = hero;
    this.messageService.add(`HeroService: Selected hero id=${hero.id}`);
  }
```

# [Final code review](https://angular.io/tutorial/toh-pt4#final-code-review)

# Summary
1. Service
- create
- inject
- observable
2. service-in-service