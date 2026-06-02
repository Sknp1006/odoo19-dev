<!-- Based on Odoo 19 Documentation by Odoo SA, licensed under CC BY-SA 4.0 -->
# Hooks


`Owl hooks <https://github.com/odoo/owl/blob/master/doc/reference/hooks.md>`_ are a
way to factorize code, even if it depends on some component lifecycle. Most hooks
provided by Owl are related to the lifecycle of a component, but some of them (such as
`useComponent <https://github.com/odoo/owl/blob/master/doc/reference/hooks.md#usecomponent>`_)
provide a way to build specific hooks.

Using these hooks, it is possible to build many customized hooks that help solve
a specific problem, or make some common tasks easier. The rest of this page
documents the list of hooks provided by the Odoo web framework.


# useAssets


## Location


`@web/core/assets`

## Description


See the section on [lazy loading assets](frontend/assets/lazy_loading) for
more details.


# useAutofocus


## Location


`@web/core/utils/hooks`

## Description


Focus an element referenced by a t-ref="autofocus" in the current component as
soon as it appears in the DOM and if it was not displayed before.

```javascript
 import { useAutofocus } from "@web/core/utils/hooks";

 class Comp {
   setup() {
     this.inputRef = useAutofocus();
   }
   static template = "Comp";
 }
```

```xml
 <t t-name="Comp">
   <input t-ref="autofocus" type="text"/>
 </t>
```

## API


.. js:function:: useAutofocus()

    :returns: the element reference.


# useBus


## Location


`@web/core/utils/hooks`

## Description


Add and clear an event listener to a bus. This hook ensures that
the listener is properly cleared when the component is unmounted.

```javascript
 import { useBus } from "@web/core/utils/hooks";

 class MyComponent {
   setup() {
     useBus(this.env.bus, "some-event", event => {
       console.log(event);
     });
   }
 }
```

## API


.. js:function:: useBus(bus, eventName, callback)

    :param EventBus bus: the target event bus
    :param string eventName: the name of the event that we want to listen to
    :param function callback: listener callback


# usePager


## Location


`@web/search/pager_hook`

## Description


Display the [Pager](frontend/pager) of the control panel of a view. This hooks correctly sets `env.config` to provide the props to the pager.

```javascript
 import { usePager } from "@web/search/pager_hook";

 class CustomView {
   setup() {
     const state = owl.hooks.useState({
       offset: 0,
       limit: 80,
       total: 50,
     });
     usePager(() => {
       return {
         offset: this.state.offset,
         limit: this.state.limit,
         total: this.state.total,
         onUpdate: (newState) => {
           Object.assign(this.state, newState);
         },
       };
     });
   }
 }
```

## API


.. js:function:: usePager(getPagerProps)

    :param function getPagerProps: function that returns the pager props.


# usePosition


## Location


`@web/core/position_hook`

## Description


Helps positioning an HTMLElement (the `popper`) relatively to another
HTMLElement (the `reference`). This hook ensures the positioning is updated when
the window is resized/scrolled.

```javascript
 import { usePosition } from "@web/core/position_hook";
 import { Component, xml } from "@odoo/owl";

 class MyPopover extends Component {
   static template = xml`
     <div t-ref="popper">
       I am positioned through a wonderful hook!
     </div>
   `;

   setup() {
     // Here, the reference is the target props, which is an HTMLElement
     usePosition(this.props.target);
   }
 }
```

> **Important:** You should indicate your `popper` element using a `t-ref directive <https://github.com/odoo/owl/blob/master/doc/reference/hooks.md#useref>`_.

## API


.. js:function:: usePosition(reference[, options])

    :param reference: the target HTMLElement to be positioned from
    :type reference: HTMLElement or ()=>HTMLElement
    :param Options options: the positioning options (see table below)

> **Example:** 

```javascript
import { Component, xml, useRef } from "@odoo/owl";
import { usePosition } from "@web/core/position_hook";

class DropMenu extends Component {
  static template = xml`
    <button t-ref="toggler">Toggle Menu</button>
    <div t-ref="menu">
      <t t-slot="default">
        This is the menu default content.
      </t>
    </div>
  `;

  setup() {
    const toggler = useRef("toggler");
    usePosition(
      () => toggler.el,
      {
        popper: "menu",
        position: "right-start",
        onPositioned: (el, { direction, variant }) => {
          el.classList.add(`dm-${direction}`); // -> "dm-top" "dm-right" "dm-bottom" "dm-left"
          el.style.backgroundColor = variant === "middle" ? "red" : "blue";
        },
      },
    );
  }
}
```


# useSpellCheck


## Location


`@web/core/utils/hooks`

## Description


Activate the spellcheck state to an input or textarea on focus by a `t-ref="spellcheck"` in
the current component. This state is then removed on blur, as well as the red outline, which
improves readability of the content.

The hook can also be used on any HTML element with the `contenteditable` attribute. To disable
spellcheck completely on elements that might be enabled by the hook, set explicitly the
`spellcheck` attribute as `false` on the element.

> **Example:** In the following example, the spellcheck will be enabled on the first input, the textarea and the div with `contenteditable="true"`.

```javascript
 import { useSpellCheck } from "@web/core/utils/hooks";

 class Comp {
   setup() {
     this.simpleRef = useSpellCheck();
     this.customRef = useSpellCheck({ refName: "custom" });
     this.nodeRef = useSpellCheck({ refName: "container" });
   }
   static template = "Comp";
 }
```

```xml
 <t t-name="Comp">
   <input t-ref="spellcheck" type="text"/>
   <textarea t-ref="custom"/>
   <div t-ref="container">
     <input type="text" spellcheck="false"/>
     <div contenteditable="true"/>
   </div>
 </t>
```

## API


.. js:function:: useSpellCheck([options])

    :param Options options: the spellcheck options (see table below)