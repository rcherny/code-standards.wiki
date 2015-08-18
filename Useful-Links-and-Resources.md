# Useful Front End Engineering Resources

A broad, and (hopefully evolving) set of general information regarding Front End Engineering (F2E) at Roundarch Isobar. We are looking into some ways to better maintain a list such as this in the near future.

> Some of this may end up referenced in the next generation version of our coding guidelines (TBD). Please see [Standards.Next](https://github.com/isobar-idev/code-standards/wiki/Standards.Next-%7C-Master.Next-Roadmap).

Please contact us for corrections or additions.

# Other Standards Guidelines

 - [Code Guide by @mdo](http://mdo.github.io/code-guide/)
 - [JavaScript Style Guides and Beautifiers](http://addyosmani.com/blog/javascript-style-guides-and-beautifiers/)
 - [Aloha Editor Guides - JavaScript](http://www.alohaeditor.org/guides/style_guide.html)
 - [Douglas Crockford's JavaScript Conventions](http://javascript.crockford.com/code.html)
 - [Github JS and CSS Styleguide](https://github.com/styleguide)
     + [Github JS Styleguide](https://github.com/styleguide/javascript)
     + [Github CSS Primer](http://primercss.io/)
 - [Interactive Development Best Practices](http://joemorgan.github.io/Developer-Docs/)
 - [Viget's old FED Docs](https://github.com/greypants/FED-docs/tree/patch-1)
 - [FF0000 (red) Front-end Development Guides](http://ff0000.github.io/Front-End-Development-Guidelines/)
 - [Starbucks Style Guide](http://www.starbucks.com/static/reference/styleguide/)
 - [Wordpress Core Contributors Guide](https://make.wordpress.org/core/handbook/about/)
     + [WordPress Core Contributors CSS Guide](https://make.wordpress.org/core/handbook/best-practices/coding-standards/css/)
     + [WordPress Core Contributors HTML Guide](https://make.wordpress.org/core/handbook/best-practices/coding-standards/html/)
     + [WordPress Core Contributors JS Guide](https://make.wordpress.org/core/handbook/best-practices/coding-standards/javascript/)
 - [CSS Tricks Style Guides](https://css-tricks.com/css-style-guides/)

# Other Resources

 - [JS Wiki](https://github.com/bebraw/jswiki/wiki)
 - [Six Steps for Approaching the Next JavaScript](http://developer.telerik.com/featured/six-steps-for-approaching-the-next-javascript/)
 - [Github Resources](http://bradfrost.com/blog/post/gitgithub-resources/)
 - [Introduction to JSDoc](http://www.2ality.com/2011/08/jsdoc-intro.html)
 - [BBC's Future Media Standards](http://www.bbc.co.uk/guidelines/futuremedia/technical/)
 - [A Baseline For Front-end Developers](http://rmurphey.com/blog/2012/04/12/a-baseline-for-front-end-developers/)
 - [Front-end Stuff](https://github.com/moklick/frontend-stuff)
 - [Design Principles](http://principles.adactio.com/)
 - [Filterable WCAG Reference](https://github.com/vigetlabs/interactive-wcag)
 - [The CSS At...](https://css-tricks.com/css/)
 - [Medium's LESS Coding Guidelines](https://gist.github.com/fat/a47b882eb5f84293c4ed)

# HTML5

"HTML5" is a highly misused term. There is the marketing angle and the technical angle. People and organizations say that they want "HTML5" but sometimes have no idea what they mean, or that what they really mean is that they want new features based on:

 * HTML5 Specs
 * HTML5-related Specs
 * CSS3
 * Techniques being made available in modern browsers via new JavaScript API's

Call it the HTML5 family, whatever you want to call it, it's the stuff driving the new wave of browser-based innovation coming from Mozilla, Google, Apple, Opera, and yes, even Microsoft (IE10+ supports HTML5-related technology in some compelling ways).

The JavaScript (JS) angle is incredibly important because as browser's JavaScript engines have gotten faster the browser manufacturers and Front End Engineers have pushed limits and begun to exploit the API's that are available to do some amazing things. Please see the JS section below.

## HTML5 Really Defined

This is an older article (2010) but it helps explain a lot of the confusion:

 * [HTML5 Defined - Not Just Marketing](http://blog.codinginparadise.org/2010/06/html5-defined-its-not-just-marketing.html)

And from (formerly) Isobar's own Rob Larsen: 

 * [HTML5, CSS3, and related technologies](http://www.ibm.com/developerworks/web/library/wa-webstandards/)

## Features, In General

These are not HTML5 specific features, but they're very frequently tossed into the same buckets.

 * Canvas
 * SVG
 * localStorage
 * File System API
 * Web Sockets API
 * Geolocation
 * Full Screen API
 * WebGL
 * Navigation History (pushState) API
 * Audio, Video, etc.
 * Offline Application Cache
 * Web Workers (threaded JavaScript)
 * Web Fonts / Font Embedding
 * CSS Transitions
 * CSS Transforms

## Some HTML5-related Links

Additional links that are resources and learning references:

 * [The Spec: HTML5: A vocabulary and associated APIs for HTML and XHTML](http://www.w3.org/TR/html5/)
 * [HTML5 Can Presentation](http://www.htmlfivecan.com/)
 * [WHATWG HTML5 Notes for Developers ](http://developers.whatwg.org/)
 * [Dive Into HTML5](http://diveintohtml5.info/)
 * [HTML5 Rocks](http://www.html5rocks.com)
 * [Developing HTML5 for a Cross Browser World - Presentation](http://dl.dropbox.com/u/39519/talks/html5-londonjs/index.html#slide1)
 * [HTML5 Infographic](http://www.focus.com/images/view/11905/)
 * [Mozilla's HTML5 Documentation](https://developer.mozilla.org/en/HTML/HTML5)

## Browser Support

Choices pertaining to browser support and more modern front end development are sometimes tough based on the target audience. Before a project starts, it will be critical to understand several things:

 * What browser versions and users are critical for the business audience?
 * If users of "older browsers" will be given the full experience, or if a gracefully degraded experience that either reduces the service's functionality, or simply loses some less important design ornamentation (e.g. rounded corners, drop shadows, gradients) is OK.

### Links

 * [Can I Use ... ?](http://caniuse.com/)
 * [HTML5 Please](http://html5please.com/)

## Progressive Techniques, Polyfils, Libraries, etc.

 * [HTML5 Boilerplate](http://html5boilerplate.com/)
 * [Modernizr](http://modernizr.com/)
 * [Yepnope JS](http://yepnopejs.com/)
 * [Twitter Bootstrap](http://twitter.github.com/bootstrap/)
 * [HTML5 Polyfills](https://github.com/Modernizr/Modernizr/wiki/HTML5-Cross-Browser-Polyfills)
 * [What is a Polyfill?](http://remysharp.com/2010/10/08/what-is-a-polyfill/)

## Staying Current

 * [HTML5 Weekly](http://html5weekly.com/archive/)
 * [JavaScript Weekly](http://javascriptweekly.com/archive/)
 * [Responsive Design Weekly](http://responsivedesignweekly.com/)
 * [Move the Web Forward](http://movethewebforward.org/)

## Build Systems

 * [Grunt: Task-based Node Build Script](https://github.com/cowboy/grunt)
 * [HTML5 Boilerplate Node.js Build Script](https://github.com/h5bp/node-build-script)
 * [Yeoman IO - An Opinionated Build Framework](http://yeoman.io/)
 * [HAML - HTML Abstraction Builder](http://haml.info/)
 * (too many to list ... more to come)

# CSS3 Approaches

 * [Google HTML and CSS Style Guide](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml)
 * [CSS Tricks](http://css-tricks.com/) especially the [Snippets](http://css-tricks.com/snippets/)
 * [CSS Deck](http://cssdeck.com)
 * [Object Oriented CSS](https://github.com/stubbornella/oocss/wiki/)
 * [SMACSS](http://smacss.com/)
 * [Idiomatic CSS](https://github.com/necolas/idiomatic-css/)
 * [SASS / SCSS](http://sass-lang.com/)
 * [LESS CSS](http://lesscss.org/)
 * [SASS vs. LESS](http://css-tricks.com/sass-vs-less/)
 * [CSS3 Please Syntax Generator](http://css3please.com/)

# JavaScript

Effectively the modern "HTML5" related family of technologies and substantial attention over the last half-dozen years to Ajax has allowed JavaScript development in the "wild" grow up and mature significantly. We are not talking about copy and past scripts any longer. Anyone who just drops scripts inline into the global scope **is doing it wrong**.

## JavaScript Coding Links

 * [Idiomatic JavaScript](https://github.com/rwldrn/idiomatic.js)
 * [Google's JavaScript Style Guide](http://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml)
 * [jQuery Core Style Guidelines](http://docs.jquery.com/JQuery_Core_Style_Guidelines)
 * [JavaScript Design Patterns Online Book](http://addyosmani.com/resources/essentialjsdesignpatterns/book/)
 * [TodoMVC Samples](http://addyosmani.github.com/todomvc/)
 * [Patterns for Large Scale JavaScript Architectures](http://addyosmani.com/largescalejavascript/)
 * [var Statements in JavaScript](http://benalman.com/news/2012/05/multiple-var-statements-javascript/)

### Books

More to come. Soon.

### Regarding Libraries, Frameworks, Etc.

 * [jQuery Fundamentals](http://jqfundamentals.com/)
 * [Backbone Fundamentals](http://addyosmani.github.com/backbone-fundamentals/)
 * [Large Scale jQuery Applications](http://addyosmani.com/blog/large-scale-jquery/)
 * [Top 10 JavaScript MVC Frameworks Reviewed](http://codebrief.com/2012/01/the-top-10-javascript-mvc-frameworks-reviewed/)
 * [Picking a JavaScript Template Engine](http://garann.github.com/template-chooser/)

### JS Module Management

 * [Writing Modular JavaScript](http://addyosmani.com/writing-modular-js/)
 * [Require JS](http://requirejs.org/)
 * [Common JS](http://www.commonjs.org/)

### JavaScript Unit Testing

More soon. Move on. Nothing to see here (actually there's plenty but ... give us time ... )

# Performance Best Practices

 * [Google's Front End Performance Rules](https://developers.google.com/speed/docs/best-practices/rules_intro)
 * [Yahoo! Exceptional Performance Rules](http://developer.yahoo.com/performance/)
 * [JavaScript Performance](https://gist.github.com/3086328)

## Performance Testing Tools

 * [Web Page Test.org](http://www.webpagetest.org/)
 * [JS Perf](http://jsperf.com/)
 * [Google Chrome Speed Tracer](https://developers.google.com/web-toolkit/speedtracer/)
 * [DynaTrace Ajax Edition](http://www.compuware.com/application-performance-management/ajax-performance-testing.html)
 * [YSlow!](https://addons.mozilla.org/en-us/firefox/addon/yslow/)
 * [Measuring Page Load Speed With Navigation Timing](http://www.html5rocks.com/en/tutorials/webperformance/basics/)

## Mobile and Handheld Development

This is a whole other topic with much to say. Suffice to say, if you're doing a major site or application doing any of the above, and you're not thinking about Mobile First, then you're doing it wrong.
 
 * [Responsive Web Design: The Book](http://www.abookapart.com/products/responsive-web-design/)
 * [Media Queries](http://mediaqueri.es/)

More to come. Really. Stay tuned.