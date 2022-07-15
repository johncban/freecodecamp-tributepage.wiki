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
  * The ```img``` tag is used for embedding image in HTML that use two attributes, such as ```src``` for image source and ```alt``` for text alternative for the image.
    * ``` 
      <div class="image">
        <img class="image" src="https://upload.wikimedia.org/wikipedia/commons/b/b0/Jose_rizal_01.jpg">
      </div>
      ```
    * ```
      ...
      <img id="image" class="image" src="https://upload.wikimedia.org/wikipedia/commons/e/e7/Jose_rizal_signature.svg">
      ...
      ```
    * ```
      <div>
        <p class="par">
        ...
        </p>
          <img class="contentImage" src="https://upload.wikimedia.org/wikipedia/commons/7/7b/José_Rizal_baptism.jpg">
        ...
      </div>
      ```
    * ``` 
      <div>
         <p class="par">
          ...
         </p>
           <img class="contentImage" src="https://upload.wikimedia.org/wikipedia/commons/4/41/Rizal-11.jpg">
           <br>
           <cite class="citeImage">
               ...
           </cite>
      </div>
      ```
    * ```
      <div>
          <p class="par">
             ...
          </p>
            <img class="contentImage" src="https://upload.wikimedia.org/wikipedia/commons/2/20/Ophthalmologist_Business_Card_of_Doctor_Jose_Rizal_from_Hong_Kong_End_of_19_Century.jpg">
            <br>
            <cite class="citeImage">
             ...
            </cite>
      </div> 
      ```
    * ```
      <div>
       <p class="par">
        ...
       </p>
       <img class="contentImage" src="https://upload.wikimedia.org/wikipedia/commons/c/ce/Josephine_Bracken_BR.jpg">
       <br>
       <cite class="citeImage">
        ...
       </cite>
      </div>
      ```
    * ```
      <div>
        <p class="par">
        ...
        </p>
           <img class="contentImage" src="https://upload.wikimedia.org/wikipedia/commons/3/3b/Rizal_execution.jpg">
           <br>
           <cite class="citeImage">
             ...
           </cite>
      </div>
      ```
- `target`
  *  The `target` attribute identifies there to open the linked document using the following attributes:
      *  `_blank` - to open a new window.
      *  `_self` - to open the link in the same window.
      *  `_parent` - to open the link in the parent frame.
      *  `_top` - to open the link in the full body of the window.
      *  `framename` - it open the link document in the named iframe.
          * ```
            <li> ...
                <ol style="list-style:none">
                  <li>
                    <a href="http://biography.yourdictionary.com/answers/biography/jose-rizal-life-timeline.html" id="tribute-link" target="_blank" >biography.yourdictionary.com
                    </a>
                  </li>
                </ol>
            </li>
            ```
          * ```
             <li> ...
               <ol style="list-style:none">
                   <li>
                     <a href="https://en.wikipedia.org/wiki/Jos%C3%A9_Rizal" id="tribute-link" target="_blank">wikipedia.org</a>
                   </li>
               </ol>
             </li>
            ```
- CSS Properties: `max-width` and `height`
  * `max-width` is a CSS property that defines the maximum width of an element that also adapts in the web page's (html body) layout. While the `height` set's the element's height.
    * ```
      .contentImage {
        ...
        max-width:400x;
        ...
      }
      
      @media (max-width: 100%) {
        ...
      }
      
      @media (max-width: auto) {
        #img-caption {
          ...
        }
      }

      img {
        max-width: 100%;
        ...
      }
      img {
        ...
        height: auto;
        ...
      }

      ```

## CSS Element Overview Summary

<img src="https://cdn.statically.io/gh/johncban/freecodecamp-tributepage/2f1d88a4/assets/info/Screen%20Shot%202022-07-14%20at%201.44.25%20AM.png">


## Javascript Accordion

Below is the accordion action documentation.

```
  /* This is a jQuery function that is called when the document is ready. It is setting up the
  accordion
  widget. */
    $(function() {
      $( "#accordion" ).accordion({
        event: "click hoverintent"
      });
    });
   
    /*
     * hoverIntent | Copyright 2011 Brian Cherne
     * http://cherne.net/brian/resources/jquery.hoverIntent.html
     * modified by the jQuery UI team
     */
    /* This is a jQuery function that is called when the document is ready. It is setting up the
      accordion
      widget. */
    $.event.special.hoverintent = {
      /* Setting up the hoverintent event. */
      setup: function() {
        $( this ).bind( "mouseover", jQuery.event.special.hoverintent.handler );
      },
      /* Unbind the mouseover event. */
      teardown: function() {
        $( this ).unbind( "mouseover", jQuery.event.special.hoverintent.handler );
      },
      /* This is the handler function for the hoverintent event. It is setting up the event to be
      triggered when the mouse is hovered over the target for a certain amount of time. */
      handler: function( event ) {
        /* Setting up the variables that will be used in the function. */
        var currentX, currentY, timeout,
          args = arguments,
          target = $( event.target ),
          previousX = event.pageX,
          previousY = event.pageY;
   
       /**
        * When the mouse moves, track the current X and Y coordinates of the mouse.
        * @param event - The event object.
        */
        function track( event ) {
          currentX = event.pageX;
          currentY = event.pageY;
        };
   
        /**
         * Clear the mousemove and mouseout events, and clear the timeout.
         */
        function clear() {
          target
            .unbind( "mousemove", track )
            .unbind( "mouseout", clear );
          clearTimeout( timeout );
        }
   
        /**
         * If the mouse has moved less than 7 pixels in either direction since the last time the
         * function was called, then trigger a hoverintent event
         */
        function handler() {
          var prop,
            orig = event;
   
          /* This is checking to see if the mouse has moved less than 7 pixels in either direction
          since the last time the function was called. If it has, then it will trigger a hoverintent
          event. If it hasn't, then it will set the previousX and previousY variables to the
          currentX and currentY variables, and set a timeout for 100 milliseconds. */
          if ( ( Math.abs( previousX - currentX ) +
              Math.abs( previousY - currentY ) ) < 7 ) {
            clear();
   
            event = $.Event( "hoverintent" );
            for ( prop in orig ) {
              if ( !( prop in event ) ) {
                event[ prop ] = orig[ prop ];
              }
            }
            // Prevent accessing the original event since the new event
            // is fired asynchronously and the old event is no longer
            // usable (#6028)
            delete event.originalEvent;
   
            target.trigger( event );
          } else {
            previousX = currentX;
            previousY = currentY;
            timeout = setTimeout( handler, 100 );
          }
        }
   
       /* This is setting up the timeout for the hoverintent event. It is setting the timeout to 100
       milliseconds. It is also binding the mousemove and mouseout events to the target. */
        timeout = setTimeout( handler, 100 );
        target.bind({
          mousemove: track,
          mouseout: clear
        });
      }
    };
```
