[Checklist](Home) &raquo; [Content](Home#Content)

# ✓ Child Independence

*Can you use the component with a wide range of child element types?*

It’s fine for a component to treat certain types of children specially (e.g., a `<select>` treats `<optgroup>` children differently than `<option>` children), but if a component treats all its children in the same general way, it’s preferable if children can be of any element type.

A component can still impose appropriate restrictions for the kinds of child elements it will support. E.g., an inline element only wants to support inline children. The primary concern here is to avoid introducing unintentional inflexibility when none is necessary.

For example, you might design a carousel component with the expectation that all of its children will be images. However, other people may wish to use your carousel component with other types of children. They may want to use child elements that are effectively images (SVG elements, or custom elements that compose multiple `<img>` elements, etc.), or arbitrary content including text, video, etc. If your carousel rigidly expects only children with the `<img>` tag, its utility may be artificially constrained.

If your component is designed to host child elements only of a particular custom class, you may still want to avoid expressing an expectation that children have a specific tag. Among other things, you may want to allow developers to create subclasses of the particular custom class you have in mind, in which case the child elements might have a different tag.