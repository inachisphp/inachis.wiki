Inachis' dialog system will automatically attempt to attach click events to any HTML element with a `dialog__link` class.

## Data Attributes
### `data-buttons`
This is a base-64 encoded description of the button to include in the bottom bar of the dialog. An example value of this is: `eyJ0ZXh0IjoiQ2hvb3NlIEltYWdlIiwiY2xhc3MiOiJidXR0b24gYnV0dG9uLS1wb3NpdGl2ZSIsImRpc2FibGVkIjp0cnVlfQ==`; this translates to: `{"text":"Choose Image","class":"button button--positive","disabled":true}` - this will add a button which is disabled by default, and labelled as 'Choose Image', with classes 'button' and 'button--positive'.

### `data-class-name`
A class to be applied to the dialog containing element for use with styling, etc.

### `data-target`
If this dialog will return something to be used by an object (e.g. image src for a post) then this represents where it should go

### `data-template-name`
The value of which will be used in `/incc/ax/**template-name**/get`, and will trigger an Ajax request to that on requesting the dialog. A route will need defining in Symfony, with a link to the appropriate view(s).

### `data-title`
The title of the dialog box

## Example
This example is used by the Image Manager:
`<button href="#" class="button button--information dialog__link"`
            `data-buttons="eyJ0ZXh0IjoiQ2hvb3NlIEltYWdlIiwiY2xhc3MiOiJidXR0b24gYnV0dG9uLS1wb3NpdGl2ZSIsImRpc2FibGVkIjp0cnVlfQ=="`
            `data-class-name="dialog__imageManager"`
            `data-target="{{ id }}"`
            `data-template-name="image-manager"`
            `data-title="{% trans %}admin.dialog.image_manager.title{% endtrans %}"`
            `type="button"`
`>Choose Image</button>`