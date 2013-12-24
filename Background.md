The other day I was reading [an article over at wpmu.org](http://wpmu.org/is-responsive-design-holding-wordpress-back/) that asked the question whether the responsive design hype is perhaps killing the innovation in WordPress themes development.

I definitely agree that responsive should not be used as a one-size-fits-all solution.

Personally I find it nice that a tablet version and a desktop version look more or less similar, but I wholeheartedly disagree that it should also look similar on smart phones and/or small tablets.

Currently theme developers still tend to work from big to small instead of embracing the [Mobile First](http://www.lukew.com/ff/entry.asp?933) approach.

On [my own website](http://senlinonline.com), which I built with [Foundation 4](http://foundation.zurb.com), I show a lot less content on small screens than I do on "the big screen". Foundation 4 has very useful classes built in to "conditionally" show content depending on the width of the browser window.

Naturally not everyone can build his or her website on Foundation, so that is the reason that I have developed the SO Responsive Content plugin. I have taken similar classes as Foundation 4 has, but simplified things a little bit:

* show/hide for small (up to 768px)
* show/hide for medium (between 768px and 1280px)
* show/hide for large (from 1280px up)

_(Foundation actually uses show/hide for small, medium down, medium, medium up, large down, large, large up, xlarge)_

With these classes it becomes very simple to show or hide content for these specific browser widths! As an example you can make the text on your "About" page much longer for people that visit your site using a large screen, whereas you show people on small(er) screens just the main points. On the other end of the spectrum you can make a telephone number only clickable (i.e. with a link that goes to the phone app of the device) for small screens, whereas for large screens you won't be needing a link there.
