HI.

I have created this document to list all your possible scenarios for the UI framework. Please contribute by adding your own scenario with 

```
> should feed my cat
```

and I'll comment and schedule the feature to my development cycle.


## Forms

> Labels should be translatable.

Absolutely agree, although will need to see what's the best practice on getting translations.

> I guess the language of names of values in select lists/checkboxes is out-of-scope for your project?

Actually i can pull related entity names from the lists, so it's included. As for the static values (e.g. male/female) it is also translatable.

> I need to be able to create repeating sets of fields

You mean like having "delivery" address and "billing" address with the identical outline? That should be possible.

> For repeating sets of fields, some fields must be allowed to be empty, but I guess this is about server side logic.

Well, the default Form implementation would by default allow to input single entity, however I think multi-entry input form should be possible, something along the line of entry grid, something that could be useful to specify items on the invoice.

> Repeating sets of fields may be reordered

should be possible.

> A single repeating set of fields may be removed

doable.

> A chosen value in one select list/checkboxes may filter/alter values in a different select list/checkboxes

i was planning to implement this with dynamic field reload, e.g. f1.onChange - reload f2 with relevant values. If someone want to do filtering in java-script that could be done through a different approach.

> A select list/checkbox may trigger state change somewhere else, like checking box "A" hides all fields Y, also when Y is in a repeating set of fields. Adding a new set with field Y, must know that A is checked and also hide Y in the new form set. States may be hidden, mandatory... probably more... refresh maybe, to handle filter/alter values above.

I have been looking for various javascript libraries that handle field hide/show/disable logic. I previously had a handy javascript routine, but tehre should be something better out there. I'll keep looking but i agree this must be implemented.

> Embed arbitratry forms within other forms with a combined save button.

agreed. especially if they are across multiple tabs. Only one <form> would be added that wraps everything. Not sure how deep i want to go with default functionality, but it will be extendable.

> Checkbox tables: rows and columns are text, checkboxes in every cell to create pairs/coordinates.

my current plan on checkbox tables is to have form someplace else and pass on selection on the table as a hidden field. Perhaps table itself could do some interaction but that wouldn't be through a form. Alternatively one should be able to add table into a form and add fields as a part of render routine.

> I don't use this, but some people really like multistep forms.

for this i've planned to store form data inside session persistence and when all the steps are completed, then data would be collected and stored inside datbase. This way we can avoid JS magic. It should be doable with JS also.



## Layouts

> Layouts can be built from top-down or from bottom-up.

Implemented through delayed init().

## CSS Frameworks

> Should be possible to use with Bootstrap CSS (even if some features wouldn't work)

Will have to find a way how this is doable.