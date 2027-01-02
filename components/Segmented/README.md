A row of 2 to 5 short options where exactly one is picked. Use Tabs to switch views and a select for longer lists.

- **Label:** always give the group one. Show it above, or beside the control in a settings row.
- **Options:** one or two words each. The project supplies the wording.
- **Build it from radio inputs** in a `fieldset`, each group with its own `name`. Screen readers then announce the group and position, Tab reaches the picked option, and arrow keys change it, with no script.
- **Picked:** `selected` fill, `ink` text and a 1px `accent-text` outline, so it never relies on the fill alone.
- **Size:** `control-md` overall with `control-sm` options. On touch screens the options grow to `control-md`. Options wrap when space is short.
- **Corners:** `radius-md` outside, `radius-sm` on the options.
