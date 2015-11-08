# Using SVG for Site Development
SVGs are really cool due to their scalability w/o the need for @2x files and clean edges. There are some things you need to know before harnessing their power. 

## Some Basics
- SVGs need to be cut to edge in Illustrator, spacing in the artboard is spacing in your SVG, to do this if your designer isn't available: Select the content and then click Object > Artboard > Fit to Selected Art (you could also create a key command for this to save time)

- If there is text, make sure you Outline the text. For some reason some browsers screw up the text layout (found this out w/ Honda Map).
Also don't do something boneheaded like Outline the art and then save the working file, (your designer will probably kill you and you'll hate yourself later when the client inevitably changes the text on you)

## Illustrator

- In Illustrator do: File > Save as.. and select Format: SVG (svg) (If you have multiple Artboards in the file, select the checkbox Use Artboards and All)

- Choose SVG 1.1 and choose link and make sure "Responsive" is unchecked (you will be handling this in code.) 

- Illustrator spits out a lot of unnecessary code into the SVG, thankfully you can use an optimzer like [SVG Optimizer](http://petercollingridge.appspot.com/svg-editor).

- In Illustrator in the SVG Options window, you can also click "SVG Code..." which will pop open a window w/ the SVG code you can then copy and paste into a file or directly into your page code.  

## Choose your path
There are two ways you can go about using SVGs with proper fallback. 
- Grunticon
- Modernizr

You can also drop SVG code directly into your page, however, depending on the project, this can both not show up on older browsers and also depending on how you are using the SVG, cause performance issues. 

### Grunticon
As you can guess from the title, Grunticon is a Grunt task that processes all of the SVGs you have setup into CSS background image files with PNG fallback and a handy Script file that checks the browser and loads things appropriately. 

- https://github.com/filamentgroup/grunticon

This is great for specific things like icons, that do not need to be responsive but will remain their exact size. There is also some arguments on SVG over Icon Fonts and for good reason (https://css-tricks.com/icon-fonts-vs-svg/)

Once the Grunt task runs, make sure your CSS files and Script file are setup and working and simply call the SVGs using a class.

```
<div class="icon-src_HMN_1_2" style="width: 600px; height: 143px;" ></div>
```

_Note: Grunt Icon works back to IE9 from my tests, if you need to support IE8, other measures might need to be added in addition to using this task._

### Modernizr
Modernizr is a very handy library to help you target those older browsers that suck the fun out of the party. If you are using SVGs but need PNG fallback and need both to be responsive, Modernizr is the way to go.

- http://modernizr.com

Using jQuery (or Javascript) and Modernizr, you can drop this code in below the two scripts and detect whether to load the PNG fallback. 

_NOTE: You will need to cut a PNG from the same Illustrator file, be sure to size this appropriately for your needs._

```
if(!Modernizr.svg) {
    $('img[src*="svg"]').attr('src', function() {
        return $(this).attr('src').replace('.svg', '.png');
    });
}
```

```
if (!Modernizr.svg) {
    var imgs = document.getElementsByTagName('img');
    var endsWithDotSvg = /.*\.svg$/
    var i = 0;
    var l = imgs.length;
    for(; i != l; ++i) {
        if(imgs[i].src.match(endsWithDotSvg)) {
            imgs[i].src = imgs[i].src.slice(0, -3) + 'png';
        }
    }
}
```

Code and more info sourced from: http://toddmotto.com/mastering-svg-use-for-a-retina-web-fallbacks-with-png-script/

Once Modernizr is all set up, you can use SVGs in 
```
<object> <iframe> <embed> <svg> and the popular and preferred <img>
```

### Examples

If you want to see both Grunt and Modernizr in action, visit this link and pull up in an old IE browser. [Grunt and Modernizr Tests](http://safraninsound.com/svg-test/svg/preview.html)

## Animation

I can only scratch the surface here, but here are some basics and good libraries out there and a couple of CodePens.

### SMIL and Basic SVG Animation 

Sara Soueidan wrote an incredibly in depth article on CSS Tricks regarding SVG Animation using SMIL. [CSS Tricks SVG Animation](https://css-tricks.com/guide-svg-animations-smil/)

One important link in her article is a list of what is available to animate in an SVG: [What can I animate in SVG](http://www.w3.org/TR/SVG2/animate.html#AnimationAttributesAndProperties)

Here's a [Codepen](http://codepen.io/jreid/pen/pJjZmg) I made using <animate> to change the Social Driver D different colors in a loop.

And another [Codepen](http://codepen.io/SaraSoueidan/pen/e883265849147a0a4b712c5960c448a8) that moves a circle on click.

One important note is I've read SMIL doesn't work in IE or Opera, there might be polyfills and as always test. 

### Snap SVG

[Snap](http://snapsvg.io/) is a js library that allows you to create SVGs or pull in SVGs and animate them using (duh) Javascript. 

Here is a [Codepen](http://codepen.io/rachsmith/pen/BqpCd) using Snap that should be familiar to all of us for displaying data.

### Greensock GSAP

[GSAP](http://greensock.com/gsap) is yet another library (that claims it's fast) and allows for animating SVGs. 

Here's a [Codepen ](http://codepen.io/jreid/pen/WvNYpr) I made using an icon Dan had for WDCEP that animates the arrow on hover. 