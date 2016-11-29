
```javascript


sass/
|
|-- base/                          # Common modules
|   |-- _base.scss                 # Include to get all modules
|   |-- _reset.scss                # reset
|   |-- _typography.scss           # font
|   ...
|
|-- fonts/                         # fonts
|   |-- _font-nanumgothic.scss     # nanumgothic
|   ...
|
|-- pages/                         # Partials
|   |-- _main.scss                 # page
|   |-- _sub.scss                  # page
|   ...
|
|-- partials/                      # Partials
|   |-- _layout.scss               # layout
|   |-- _header.scss               # header
|   |-- _footer.scss               # footer
|   |-- _search.scss               
|   |-- _navigation.scss           
|   ...
|
|-- utils/                         # Partials
|   |-- _media-queries.scss        # mediaqueries
|   |-- _mixins.scss               # mixins
|   |-- _variable.scss             # variable
|   ...
|
|-- vendor/                        # CSS or Sass from other projects
|   |-- _jquery.bxslider.scss
|   ...
|
|-- sub-project/                    # CSS or Sass from other projects
|   |-- base/
|   |-- pages/
|   |-- partials/
|   |-- _sub-project.scss
|   ...
|
`-- style.scss                     # primary Sass file
`-- sub-project.scss               # other Sass file


```
