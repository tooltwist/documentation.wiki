All Mustache widget receive a property that can be used to determine if they are being rendered for the Designer.
This gives the template to ability to produce output specific to the Designer:

* Has no interaction, so it will not interfere with the Designer's drag and drop. (e.g. fields are disabled)
* Only uses classes available in the Designer.

The appearance may not be exactly the same as in production, but it best if it looks at least similar.


Note that for the mustache template to be used in the Designer, if you are using a custom widget you must not have a `renderForDesigner()` function.

