TO DO tech
====
* set a service for SVG (which are stocked in the server)
* set a service for config (which are stocked in the server)

Bootstrap the project : 
* angular
* angular cli
* angular gridster
* D3.JS

Project bootstrap history
====
* ng init
* set travis conf file
* add D3 dependency : https://www.npmjs.com/package/d3
* test conf : change karma istanbul to karma coverall
* include gridster angular2-grid (https://github.com/BTMorton/angular2-grid)
* add angular material



Test
====
* Karma (test unitaire)
* Protactor (test de validation / end-to-end)



Include angular2-grid [not needed anymore]
===
HERE IS THE COMMIT TO SEE EXACTLY THE FILE CHANGED : 
* copy the 4 folders in angular2-grid/src/ (componentes, directives, interfaces and modules) + main.ts NgGrid.css. Paste them in svg-animator/src/app/angular2-grid.
* add these 2 lines to your module file : 
    1. `import { NgGridModule } from './angular2-grid/modules/NgGrid.module';`
    2. `imports: [... , NgGridModule, ...]`

* add this to your template : 
```typescript
<div [ngGrid]="{'resizeable': false, 'margins': [5, 10]}">
    <div *ngFor="let box of boxes" [(ngGridItem)]="box.config">
        <div class="handle title">{{box.title}}</div>
        <p>{{box.text}}</p>
    </div>
</div>
```

* modify your component.ts to look like this : 

```typescript
import { Component } from '@angular/core';

import { NgGrid } from './angular2-grid/directives/NgGrid';

import { NgGridItem } from './angular2-grid/directives/NgGridItem';

import { NgGridConfig, NgGridItemConfig, NgGridItemEvent } from "./angular2-grid/interfaces/INgGrid";

interface Box {
	id: number;
	config: NgGridItemConfig;
}
@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css', './angular2-grid/NgGrid.css']
})
export class AppComponent {
   private boxes: Array<Box> = [];
  title = 'app works!';
  private gridConfig: NgGridConfig = <NgGridConfig>{
		'margins': [5],
		'draggable': true,
		'resizable': true,
		'max_cols': 0,
		'max_rows': 0,
		'visible_cols': 0,
		'visible_rows': 0,
		'min_cols': 1,
		'min_rows': 1,
		'col_width': 2,
		'row_height': 2,
		'cascade': 'up',
		'min_width': 50,
		'min_height': 50,
		'fix_to_grid': false,
		'auto_style': true,
		'auto_resize': false,
		'maintain_ratio': false,
		'prefer_new': false,
		'zoom_on_drag': false,
		'limit_to_screen': true
	};
	constructor() {
		for (var i = 0; i < 4; i++) {
			const conf = this._generateDefaultItemConfig();
			conf.payload = 1 + i;
			this.boxes[i] = { id: i + 1, config: conf };
		}
	}
	private _generateDefaultItemConfig(): NgGridItemConfig {
		return { 'dragHandle': '.handle', 'col': 1, 'row': 1, 'sizex': 1, 'sizey': 1 };
	}
}
```

After BTMorton fix, it's much more simple : 
npm install --save angular2-grid

In app.module.ts : `import { NgGridModule } from 'angular2-grid';` and `imports: [
    NgGridModule]`

In app.component.ts : `import { NgGridConfig, NgGridItemConfig } from "angular2-grid";`