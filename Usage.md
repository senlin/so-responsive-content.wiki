You can use the SO Responsive Content plugin basically for any Post Type.

Although possible, **I strongly discourage** using the classes with images. The reason is that the SO Responsive Content plugin only uses media queries with `display: block;`, `display: inline-block;` and `display: none;`. 

If you were to add a large image to only show on large screens, a medium image to show on tablets and a small image to show on smart phones, then the person visiting your site using a phone has to download all 3 images, which can have a major impact on the data plan of the visitor!
 
To conditionally show images it is much, much better to implement the [MobileDetect script](http://mobiledetect.net) on your site.