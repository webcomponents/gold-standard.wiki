[Checklist](Home) &raquo; [API](Home#API)

# ✓ Internal Property Change Events

*Does the component raise property change events when — and only when — properties change in response to internal component activity?*

Your component may have properties that can be changed in response to activity that only your component can easily know about. For example:

* Your component has a button or other interactive element that causes a property to change.
* Your component sets a timeout that causes a property to change.
* Your component initiates an asynchronous action that, when completed, will cause a property to change.

In these situations, your component should raise a property change event to let the component's host know the property has changed.

However, your component should _not_ raise a property change events in response to _external_ actions:

* The component's host directly sets a property from the outside, or sets an attribute that maps to a property.
* The component's host invokes a method on the component that in turn changes a component property.

In these situations, the component's host already knows a property is changing, so raising property change events is unnecessary and could negatively affect performance.

# Example
