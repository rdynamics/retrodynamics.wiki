Retro Dynamics is a "component-based" game engine, meaning that it is built around the idea of _component_s. A component is a general structure that performs one particular game action. For example, a "healthbar" component would be a component that displayed the current health of an in-game character. Every component is attached to an _entity_, which is merely a container for components. So a "player" entity might have a component to control movement and the above-mentioned healthbar component.

Components also include things like graphical renderers. Rather than writing code to handle specific graphical rendering for every object, there can be a single graphical rendering component that is attached to every object that needs to be drawn on screen.

The idea of components usually manifests itself in object-oriented languages, as then there is merely a component base class that each component inherits from. C, however, it not inherently object-oriented, so components are a bit more complex.

A component object in Retro Dynamics is merely a pointer to a structure holding that component's data. Indexed backwards from the component is a pointer to the component vtable, which stores the component methods called by the game engine itself.

Defining a component is done through four macros - `declare_body`, `declare_update`, `declare_tick`, and `declare_head`, in that order. The easiest way to see how this works is to look at an example:
```C
#include <retrodyn/component.h>

#include <stdio.h>

declare_body(demo, {
    int value;
});

declare_update(demo, {
    printf("update called: value = %d\n", self->value);
});

declare_tick(demo, {
    printf("tick called: value = %d\n", self->value);
});

declare_head(demo);
```
This creates a component called "demo." It's data consists of a single int - `value` - and its two built-in methods merely print out that they were called and what the value is. It isn't particularly obvious what's special about this. We can easily call these methods:
```C
void start() {
    demo *mydemo = c_new(demo);

    mydemo->value = 15;

    c_update(mydemo); //Call overridden methods
    c_tick(mydemo);

    c_free(mydemo);
}
```
The thing that is powerful is that the 'demo' type annotation is basically unnecessary for this example:
```C
void start() {
    component mycomp = c_new(demo);

    ((demo*)mycomp)->value = 15;

    c_update(mycomp); //Call overridden methods
    c_tick(mycomp);

    c_free(mycomp);
}
```
And what is even more powerful is that it is possible to test - at runtime - if the component is a certain type.

```C
void start() {
    component mycomp = c_new(demo);

    if(c_isa(mycomp, demo)) {
        ((demo*)mycomp)->value = 15;
    }

    c_update(mycomp); //Call overridden methods
    c_tick(mycomp);

    c_free(mycomp);
}
```