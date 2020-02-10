Inachis' dialog system will automatically attempt to attach click events to any HTML element with a `dialog__link` class. The contents of this will be based upon `data-template-name`; the value of which will be used in `/incc/ax/**template-name**/get` so will need a Route defining in Symfony.

`data-buttons`
This is a base-64 encoded description of the button to include in the bottom bar of the dialog.

`data-class-name`


`data-target`


`data-template-name`


`data-title`

**Example**
`<button href="#" class="button button--information dialog__link"
            data-buttons="eyJ0ZXh0IjoiQ2hvb3NlIEltYWdlIiwiY2xhc3MiOiJidXR0b24gYnV0dG9uLS1wb3NpdGl2ZSIsImRpc2FibGVkIjp0cnVlfQ=="
            data-class-name="dialog__imageManager"
            data-target="{{ id }}"
            data-template-name="image-manager"
            data-title="{% trans %}admin.dialog.image_manager.title{% endtrans %}"
            type="button"
>Choose Image</button>`