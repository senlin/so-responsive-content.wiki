At first I was thinking to use shortcodes that the user can then add to the content, but a comment on the article [Dealing with shortcode madness](http://justintadlock.com/archives/2011/05/02/dealing-with-shortcode-madness#comment-335205) changed my mind. Although written more than two years ago, the solution that [Jan Fabry](http://wordpress.stackexchange.com/users/8/jan-fabry) offers in his comment fortunately still works. 

To be honest I never use the Visual Editor and I never looked close at it, so it was quite some fun to learn of all the possibilities that [TinyMCE](http://www.tinymce.com/tryit/custom_formats.php) actually has!

The SO Responsive Content plugin adds a Styles drop down menu to the first line of the TinyMCE Editor:

![SO Responsive Content Styles dropdown menu](http://wpti.ps/wp-content/uploads/styles-dropdown-menu.png)

Once the user has selected a visibility class, the plugin shows that in 3 locations:

![SO Responsive Content Visual Editor](http://wpti.ps/wp-content/uploads/visual-editor.png)

1. as selected in the drop down menu
2. with a "button" in front of the selector
3. in the path

At first I was thinking of using some kind of color coding to show a user that this particular selector had a certain style, but in the end I settled for these - in my opinion - less intrusive "buttons" in front of each element.

The plugin already comes with all the styles necessary to show the elements on or hide them from the front end, so all you need to do is save your Post, Page or other Post Type and visit your site from a few different devices (or resize your browser) to see your content change depending on the width of the browser!