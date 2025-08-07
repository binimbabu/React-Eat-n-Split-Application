Split components

components if bigger in size then need to split the components into smaller components. Similarly if there are more props in one component then also we need to split the components.
These 2 problems make it too hard to reuse (big components hard to reuse). Complex code hard to understand and use.
Many Small components will result in confusing the codebase. Too abstracted when using small components.

4 criteria for splitting a Ui into components

1. Components splitted based on the logical separation of content or layout of a web page.
2. Make some of the components reusable.
3. Each component has a defined responsibility.
4. Personal coding style.

1. When to create a new component

Start with a relatively big component (not too big) , then split it inot smaller components as it becomes necessary.


1. Components splitted based on the logical separation of content or layout of a web page.

Does the component contain pieces of content or layout that dont belong together. (the its a good idea to create a new component)

2. Make some of the components reusable.

Is it possible to reuse part of the component then go with reusability.

3. Each component has a defined responsibility.

Is the component doing too many different things. Does the component rely on too many props.


General guidelines

Creating a new component creates a new abstraction. Abstractions have a cost, because more abstractions require more mental energy to switch back and forth between components. So try not to create new components too early.
Name a component according to what it does or what it displays. Never declare  a new component inside another component.
Smaller components are more re-usable as larger components are less re-usable. 
