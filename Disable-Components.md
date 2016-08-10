To quickly disable a component, we disable its button.
First we must find where it is created in the `__init__` function of the `GUIApp` class. The buttons are all `TTKButton` or `Button` objects, and they are created in lines that look like this:

`self.cc_button = TTKButton(self.system_cleanup_group, text="CCleaner", command=run_cc_defer)`

To find a specific button look for the text of the button to be the value assigned to the 'text' argument of the `TTKButton` or `Button` constructor. In the above example we see `text="CCleaner"` for _CCleaner_.

In order to disable the button, we add `state=DISABLED` as an additional keyword argument. Our example line would then become 

`self.cc_button = TTKButton(self.system_cleanup_group, text="CCleaner", command=run_cc_defer, state=DISABLED)`

and the specified button will now be disabled, greyed out and unclickable.