# Compact print sections

Adds an opt-in compact sections presentation to the shared print dialog. It moves the existing native driver action to the footer, keeps the Done/Print/Cancel meanings and held-answer behavior, and narrows the preview using the theme's plot-width metric. Other layouts and callers retain the existing presentation.

Header fields participate in the same automation field routing as section fields, so a PPD field can be moved without losing its automation binding. Existing widgets, labels and theme colors are reused. No printer backend or job settings are changed.

This experimental fork is for review and application integration. Windows compilation, print UI checks and rendered accessibility verification will run in the consuming application's manual workflow; they have not run at the time of this source commit.
