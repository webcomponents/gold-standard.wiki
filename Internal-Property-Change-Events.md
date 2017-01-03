[Checklist](Home) &raquo; [API](Home#API)

# ✓ Internal Property Change Events

*Does the component raise property change events when — and only when — properties change in response to internal component activity?*

Your component may have properties that can be changed in response to activity that only your component can easily know about. For example:

* Your component has a button or other interactive element that causes a property to change.
* Your component sets a timeout that causes a property to change.
* Your component initiates an asynchronous action that, when completed, will cause a property to change.

In these situations, your component should raise a property change event to let the component's host know the property has changed. The standard convention is that an internally-generated change to property called `fooBar` should raise an event called `foo-bar-changed`. That is, map the camel case property name to kebab case and add `-changed`.

However, your component should _not_ raise a property change events in response to _external_ actions:

* The component's host directly sets a property from the outside, or sets an attribute that maps to a property.
* The component's host invokes a method on the component that in turn changes a component property.

In these situations, the component's host already knows a property is changing, so raising property change events is unnecessary and could negatively affect performance.

# Example

Consider a `Counter` component which maintains a `count` property and offers a button that increments that count. Clicks on the button count as internal changes, so when the `count` property changes as a result of a click, the component should raise a `count-changed` event. However, directly setting the `count` property or `count` attribute should _not_ raise the `count-changed` event.

    const counter = new Counter();
    counter.count = 0; // External change to property; shouldn't raise change event.
    counter.setAttribute('count', 0); // Ditto

# Pattern

A natural place to raise property change events is in a property setter, as this colocates related code and ensures the event will be raised consistently. However, a property setter on its own has no way of knowing whether the setter was invoked in response to internal or external activity.

A simple pattern for handling this is to have a component maintain an internal flag that indicates whether current component activity is being performed in response to internal activity, and should therefore raise property change events. In this pattern, the component sets the internal flag at the beginning of any UI event handler, timeout, Promise, or other form of asynchronous callback. At the end of the handler, the flag is cleared.

    const raiseChangeEvents = Symbol();

    class Counter extends HTMLElement {
      constructor() {
        this.addEventListener('click', event => {
          this[raiseChangeEvents] = true;
          // Now we can change properties, or call methods that change properties.
          this.count++;
          this[raiseChangeEvents] = false;
        });
      }
    }

Elsewhere, the component's property setters can inspect this flag to detect whether it's doing work in response to internal activity, and should therefore raise a property change event.

    const countSymbol = Symbol('count');

    get count() {
      return this[countSymbol];
    }
    set count(value) {
      const previousValue = this[countSymbol];
      this[countSymbol] = value;
      if (this[raiseChangeEvents] && value !== previousValue) {
        // Property actually changed, and did so in response to internal activity.
        this.dispatchEvent(new CustomEvent('count-changed'));
      }
    }

[Live demo](http://jsbin.com/nopafu/edit?html,console,output)
