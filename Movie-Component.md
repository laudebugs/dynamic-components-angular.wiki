## Movie Card Component

### movie.component.html
```html
<mat-card class="example-card">
    <mat-card-header>
        <div mat-card-avatar class="example-header-image"></div>
        <mat-card-title>{{movie.title}}</mat-card-title>
        <mat-card-subtitle>{{movie.year}}, {{movie.director}}</mat-card-subtitle>
    </mat-card-header>
    <mat-card-content>
        <div class="poster">
            <img [ngSrc]="movie.poster" [alt]="movie.title + ' poster'" fill/>
        </div>
        <div class="metadata">
            <p>
                {{movie.synopsis}}
            </p>
            <mat-chip-listbox>
                <mat-chip *ngFor="let actor of movie.actors">
                    {{actor}}
                </mat-chip>
            </mat-chip-listbox>
            <mat-divider></mat-divider>
            <div class="showtimes">
                <div class="showtime" *ngFor="let showtime of movie.hours">
                    <span class="material-symbols-outlined">
                        schedule
                    </span>
                    {{showtime}}
                </div>
            </div>
            <div class="spacer"></div>
            <div class="actions">
                <button mat-stroked-button color="primary">
                    <span class="button-details">
                        <span class="material-symbols-outlined">
                            bookmark
                            </span>
                        Save For Later
                    </span>

                </button>
                <button mat-stroked-button color="primary">
                    <span class="button-details">
                        <span class="material-symbols-outlined">
                            check_circle
                            </span>
                        Mark Watched
                    </span>
                </button>
            </div>
        </div>
    </mat-card-content>

</mat-card>
```
### `movie.component.ts`: 
```ts
import { Component, Inject, InjectionToken, Optional } from "@angular/core";
import { IMovie, MovieToken } from "../movie.data";
import { SharedModule } from "../../shared.module";
import { NgOptimizedImage } from '@angular/common'

@Component({
    selector: 'app-movie',
    templateUrl: './movie.component.html',
    styleUrls: ['./movie.component.scss'],
    standalone: true,
    imports: [SharedModule, NgOptimizedImage]
})
export class MovieComponent {
    movie!: IMovie
    constructor(@Inject(MovieToken) @Optional() _movie: IMovie){}
}
```
### `movie.component.scss`
```scss
mat-card{
    margin: 1em;
}
mat-card-content{
    display: grid;
    grid-template-columns: 1fr 3fr;
    position: relative;
    gap: 1em;
    div.poster{
        min-height: 256px;
        position: relative;
        img{
            object-fit: contain;
        }
    }
}
mat-card-subtitle{
    font-family: 'IBM Plex Mono', monospace;
}
.showtimes{
    padding-top: 1em;
}
.showtime{
    font-family: 'IBM Plex Mono', monospace;
    display: flex;
    flex-direction: row;
    gap: 0.5em;
    align-items: center;
    padding: 0.25em 0;
}
div.metadata{
    height: 100%;
    display: flex;
    flex-direction: column;
}
div.spacer{
    display: flex;
    flex: 1;
}
.actions{
    display: flex;
    flex-direction: row;
    justify-content: flex-start;
    gap: 1em;
}
.button-details {
    display: flex;
    justify-content: space-evenly;
    align-items: center;
    flex-direction: row;
}
```