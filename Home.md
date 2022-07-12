# Project Wiki

This is the documentation side for freeCodeCamp Tribute Page Project.
<hr/>
<br/>

## Project Directory
The tribute page is composed of 6 files and 4 folders.
```
freecodecamp-tributepage on  master 
❯
.
├── README.md
├── assets
│   └── img
│       └── page_preview.png
├── css
│   ├── index.css
│   └── js_accordion.css
├── index.html
└── js
    └── accordion_action.js

4 directories, 6 files
```
## HTML Element Composition

#### The following HTML elements are utilized in this project:
- `id`
  * An attribute to provide unique id on each element.
    - ```id="main"``` for ```main``` tag.
    - ```id="title"``` for ```h1``` tag.
    - ```id="img-div"``` for ```figure``` tag. 
    - ```id="image"``` for ```image``` tag inside ```figure``` tag.
    - ```id="img-caption"``` for ```figcaption``` tag.
    - ```id="tribute-info"``` for ```section``` tag.
    - ```id="headline"``` for ```h3``` tag.
    - ```id="accordion"``` for ```div``` tag.
    - ```id="openModal``` for modal ```div``` tag.
    - ```id="tribute-link"``` for anchor or ```a``` tag.
- `title`
  * An HTML element attribute that show tooltip text for the mouse over on the element.
      - ```title="Close"``` for ```a``` tag modal close.
- `figure` and `div`
  * The ```figure``` tag is a self-contained content for diagrams, illustrations, photos and code listings; hence, showing a figure. While ```div``` tag is a division or section of an HTML document that can be styled with CSS through ```class``` and ```id``` attribute, and it can be manipulated by Javascript.
     *  ```
        <div>
          ...
            <figure id="img-div" class="image">
              <img id="image" class="image"src="https://upload.wikimedia.org/wikipedia/commons/e/e7/Jose_rizal_signature.svg"> 
              <figcaption id="img-caption">Jose Rizal</figcaption>
            </figure>
          ...
        </div>
        ```   
- `img`
- `target`
- CSS Properties: `max-width` and `height`

## CSS Element Composition

## Javascript Accordion
