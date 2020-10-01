## Design problem

The importance of good data capture has been explained in the wiki entry pertinent to [elementa text input](elementa text input).  The problem to solve here is how to produce a component that allows the entry of larger amounts of text.  Just as with the input elements, the component to be built incorporates a native element, in this case `<textarea />`.  The new component also provides a question label, two helper tags, an error message label, with icon for situations where color does not provide proper context, and a button to trigger a "more options" or annotation functionality.

[[images/elementa-text-area-design.png]]

### Elements

[[images/elementa-text-area-elements.png]]

1. Error message label;
2. Error icon;
3. Question label;
4. Top helper text;
5. Input control's placeholder;
6. Bottom helper text;
7. Extra option and note text;
8. More options button icon;
9. More options button label;
10. More options button;
11. Input control, type text;

### Examples

<div style="border:solid 1px #CCCCCC;margin-bottom:24px;">

```html
<elementa-text-area
   error="This field is required"
   helper-text-bottom="Helper text 2"
   helper-text-top="Helper text 1"
   more-options-label="More options"
   more-options-value="Extra option - Extra note."
   placeholder="yyyy/mm/dd"
   question="Question 1">
</elementa-text-area>
```
[[images/elementa-text-area-design.png]]

</div>

<div style="border:solid 1px #CCCCCC;margin-bottom:24px;">

```html
<elementa-text-areavalue="Text value"></elementa-text-area>
```

[[images/elementa-text-area-example-2.png]]

</div>

---

### Attributes

| Attribute name     | Type    | Description |
|--------------------|:--------|:------------|
| error              | string  | Error message to be displayed inside the _error message label_.  The presence of this attribute makes the error message text, and its icon visible. |
| helper-text-bottom | string  | Text to be displayed inside the _bottom helper label_. The presence of this attribute makes the bottom helper text visible. |
| helper-text-top    | string  | Text to be displayed inside the _top helper label_. The presence of this attribute makes the top helper text visible. |
| more-options-label | string  | Text to be displayed inside the more options label.  The presence of this attribute makes the more options button visible |
| more-options-value | string  | Text to be displayed inside the extra option - extra note field.  Even when specifying a `more-options-value`, the field won't be visible if the `more-options-label` attribute is not specified. |
| placeholder        | string  | Text to be displayed as placeholder inside the `<input type="text" />` element. |
| question           | string  | Text to be displayed inside the question label.  The presence of this attribute makes the question label visible. |
| value              | string  | Value for the `<input type="text" />` element. |

### Events
| Event name                        | Values |
|-----------------------------------|--------|

### CSS Variables
| Variable name                        | Default value |
|--------------------------------------|:-------------:|