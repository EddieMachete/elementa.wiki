## Design problem

Text capture is one of the main activities done in elementa.  We need to provide controls that:

* Make text capture simple;
* Support accessibility;
* Support multiple languages;
* Translate well from paper forms to electronic questionnaires;
* Provide proper validation and make it easy to the person entering data to know if something is not right with the data entered;
* In special cases, allow the person entering data to provide extra information or some type of annotation;
* Incorporate instructions in a visually harmonious way;
* Be customizable when it comes to styling;
* Adapt to different screen sizes;
* Work inside a table;

The answer to the design problem is a component that incorporates the native `<input type="text" />`.  It provides a question label, two helper tags, an error message label, with icon for situations where color does not provide proper context, and a button to trigger a "more options" or annotation functionality.

[[images/elementa-text-input-design.png]]

### Elements

[[images/elementa-text-input-elements.png]]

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
<elementa-text-input
   error="This field is required"
   helper-text-bottom="Helper text 2"
   helper-text-top="Helper text 1"
   more-options-label="More options"
   more-options-value="Extra option - Extra note."
   placeholder="yyyy/mm/dd"
   question="Question 1">
</elementa-text-input>
```
[[images/elementa-text-input-example-1.png]]

</div>

<div style="border:solid 1px #CCCCCC;margin-bottom:24px;">

```html
<elementa-text-input value="Text value"></elementa-text-input>
```

[[images/elementa-text-input-example-2.png]]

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