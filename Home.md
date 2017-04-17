1. [What Is Angular2gridster?](#what-is-angular2gridster)
2. Why Angular2gridster?
3. What Is The Origin Of Angular2gridster?

## What Is Angular2gridster?
It is an Angular 2 (or higher) module that provide set of components and directives to render and manage a board of widgets.
The most common use case for this is administration dashboards with widgets The components provides a lot of freedom and elasticity for usage, therefore it can be used in many different ideas.
The module provide following components/directives:
* _GridsterComponent_ - responsible for rendering board and gathering items (widgets) represented by _GridsterItemComponents_
* _GridsterItemComponent_ - represets dashboard widgets. It provides different set of features like dragging, resizing etc. This component is integral part of _GridsterComponent_ and can only be rendered inside the board.
* _GridsterItemPrototypeDirective_ - tool for adding new items in the board by drag and drop prototype element.

Learn more about "How It Works" and "How To Use".

## Why Angular2gridster?
Gridster is well known solution that helps developers to provide easy configurable and manageable dashboard solution. This project is not pure Angular 2 reflection of Gridster jQuery plugin but dedicated solution that follows some parts of the famous Gridster.
The core engine is partly taken from [GridList project](https://github.com/hootsuite/grid#faq-why-not-gridster), that is great alternative for "normal" Gridster. The GridList provides set of points that prove it (and fits Angular2Gridster as well):

> ## FAQ: Why not gridster?
> * Their README reads Ducksboard is no longer active in their development. There are a few notable forks but it's hard to assert their reliability.
> * gridster works vertically while our solution works both vertically and horizontally.
> * Our lib contains over 5 times fewer code.
gridster collisions are very basic, we pushed towards better UX and found alternative ways for dealing with collisions.
> * We wanted out-of-the-box responsiveness, and the entire grid system was build fluid, relative to any parent container.
> * We needed the grid logic to be a DOM-less lib outside the jQuery plugin. This allows us to compute grid positions on the server-side and run kick-ass fast tests with Node.

Besides that as an Angular 2 project:
* It is done with thinking about performance. It excludes not relevant events/actions from change detection (e.g. dragging) by using NgZone and "onPush" ChangeDetectionStrategy. Other solutions can generate unnecessary change detection loops.
* Dragging one widget makes space for it by moving all others 
* Resize can be done in any direction by handling any of the corner or edge of Gridster Item. This is 

## What Is The Origin Of Angular2gridster?
