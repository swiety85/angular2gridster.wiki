## Contents
1. [GridsterComponent](#GridsterComponent)
2. [GridsterItemComponent](#GridsterItemComponent)
3. [GridsterItemPrototypeDirective](#GridsterItemPrototypeDirective)

## GridsterComponent
### Inputs
* **options** - object literal with Gridster options. Object accepts following options:


| Option        | type          | Default      | Description  |
| :------------ |:-------------:|:------------:| :----------- |
| direction     | string        | 'horizontal' | Indicates gridster items floating direction. Possible options: 'horizonatl' / 'vertical' |
| lanes         | number        | 5            | Amount of grid cells dashboard is divided on. |
| widthHeightRatio | number     | 1            | What is the cell ration between width and height (e.g. if ratio will be 0.5 and widget will have size w=1, h=1 with item width=100px then height=50px).
| dragAndDrop   | boolean       | true         | Indicate whether user can reposition gridster items on board by drag n drop. |
| resizable     | boolean       | false        | Indicate whether user can resize items by drag n drop by edge or corner. |
| minWidth      | number        | 1            | When `resizable` option is enabled what is minimum width (in cell amount), the item can be resized to. |
| minHeight     | number        | 1            | When `resizable` option is enabled what is minimum height (in cell amount), the item can be resized to. |
| maxWidth      | number        |              | When `resizable` option is enabled what is maximum width (in cell amount), the item can be resized to. |
| maxHeight     | number        |              | When `resizable` option is enabled what is maximum height (in cell amount), the item can be resized to. |
| defaultItemWidth | number     | 1            | When new item is pushed without `w` attribute, this value (in cell amount) will then be assigned. |
| defaultItemHeight | number    | 1            | When new item is pushed without `h` attribute, this value (in cell amount) will then be assigned. |

* **draggableOptions** - object literal with Gridster draggable options. Object accepts following options:

| Option        | type          | Default      | Description  |
| :------------ |:-------------:|:------------:| :----------- |
| handlerClass     | string        |  | Class name as a selector for drag handler in gridster item. |

### Outputs
* **gridsterPositionChange** - event fired on each position change. As a param it provides list of [GridListItems](#GridListItem) of component that position has changed.
* **resize** - event fired on each resize. As a param it provides [GridListItem](#GridListItem) of component that size has changed.

Here is an example how template with all these attribute would look:
```html
<gridster [options]="gridsterOptions" [draggableOptions]="gridsterDraggableOptions"
          (gridsterPositionChange)="positionsChanged($event)" (resize)="itemResize($event)">
  ...
</gridster>
```

## GridsterItemComponent

## GridsterItemPrototypeDirective
