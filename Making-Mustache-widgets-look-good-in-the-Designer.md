All Mustache widget receive a property named `PAGE:DESIGNER_MODE` that can be used to determine if they are being rendered for the Designer. This gives the template to ability to produce output specific to the Designer:

* Has no interaction, so it will not interfere with the Designer's drag and drop. (e.g. fields are disabled)
* Only uses classes available in the Designer.

The appearance may not be exactly the same as in production, but it best if it looks at least similar.

    [[#PAGE:DESIGNER_MODE]]
        <!-- HTML for the Designer -->
        <input type="text" placeholder="Username" size="35" disabled="disabled">
    [[/PAGE:DESIGNER_MODE]]
    [[^PAGE:DESIGNER_MODE]]
        <!-- HTML for Production -->
        <input type="text" placeholder="Username" size="35" class="form-control" name="search" id="search" value="{{username}}">
    [[/PAGE:DESIGNER_MODE]]


Note that for the mustache template to be used in the Designer, if you are using a custom widget you must not have a `renderForDesigner()` function.
