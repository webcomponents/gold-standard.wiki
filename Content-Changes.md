[Checklist](Home) &raquo; [Content](Home#Content)

# ✓ Content Changes

*Will the component respond to runtime changes in its content (including reprojected content)?*

Many components perform processing of their children: to lay them out, extract data from them, set styles on them, etc. Take care to perform such processing:

1. When the component is first initialized, _and_
2. Whenever the component content (including distributed content) changes.

This component counts its children, but as written only supports #1 above:

```
class CountingElement extends HTMLElement {

  constructor() {
    super();
    let root = this.attachShadow({ mode: 'open' });
    root.innerHTML = `<slot></slot>`;
  }

  connectedCallback() {
    /* Count the component's children */
    /* Not good enough! Only runs when first attached. */
    this.count = this.children.length;
  }

}
```

This is insufficient, because the same processing needs to also apply when the component's contents are changed at runtime. Even if you envision your component's users typically defining content up front in static HTML, it's highly likely that someone will want to manipulate the component's content dynamically. Moreover, changes need in [distributed content](Content Distribution) should also trigger such processing.

# Monitoring content changes with `slotchange` events

The `<slot>` element supports a `slotchange` event that is invoked whenever the
nodes distributed to that slot change. By listening to this event, your
component can handle not only initial content, but any changes to the content:

```
class CountingElement extends HTMLElement {

  constructor() {
    super();
    let root = this.attachShadow({ mode: 'open' });
    let slot = document.createElement('slot');
    root.appendChild(slot);
    slot.addEventListener('slotchange', event => this.countChildren());
  }

  connectedCallback() {
    this.countChildren();
  }

  /* Count the component's children */
  countChildren() {
    this.count = this.children.length;
  }

}
```

# Monitoring content changes with a mixin

The Basic Web Components project also includes a [DistributedChildrenAsContent](https://github.com/basic-web-components/basic-web-components/blob/master/packages/basic-component-mixins/docs/DistributedChildrenAsContent.md) mixin that simplifies listening to content changes. The mixin defines a `content` property that returns the element's current distributed children. The mixin also invokes a `contentChanged` method when the element is instantiated, and whenever its children change.

Using the mixin simplifies the above example to:

```
let base = DistributedChildrenAsContent(DistributedChildren(HTMLElement));
class CountingElement extends base {

  constructor() {
    super();
    let root = this.attachShadow({ mode: 'open' });
    root.innerHTML = `<slot></slot>`;
  }

  contentChanged() {
    /* Count the component's children, both initially and when changed. */
    this.count = this.distributedChildren.length;
  }

}
```
