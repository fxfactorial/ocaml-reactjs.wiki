* How can I set the `type` attribute of an `input` element?
```ocaml
DOM.make ~tag:`input ~elem_spec:(object%js
                           val type = "checkbox"
                           val className = "toggle"
                         end)
                        [])
```