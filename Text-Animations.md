### Where can these animations be used?
These animations can be used in any Boss/Action Bars and Titles/Subtitles in the plugin. You can use multiple animations in one text to create unique messages for your players. You can test these animations with the ``/announcerplus parse`` commands.

### How do these animations work?
On each frame of the Text Animation, the animation tokens in the message will be replaced with the appropriate text. For example, if we include an animation such as ``{animate:flash:H:He:Hel:Hell:Hello:10}``, that animation token will be replaced with ``H``, then ``He``, ``Hel``, and etc.


### Animation Token syntax
The animation token syntax is as follows: ``{animation:type:args...}``, where ``type`` is replaced with the type for the desired animation, and the content of ``args...`` varies by animation.


### Animation Types
* [Flashing Text](#flashing-text)
* [Pulsing Text Color](#pulsing-text-color)
* [Scrolling Gradient](#scrolling-gradient)
* [Scrolling Text](#scrolling-text)
* [Typing Text](#typing-text)
* [Random Text Color](#random-text-color)

***

### Flashing Text
* This animation will cycle through the given texts, with an interval of the amount of ticks provided. If tick speed is not provided, it will default to 10.
* Syntax/Usage: ``{animate:flash:text...:ticks}`` (ticks optional)
  * Ex:
    * ``{animate:flash:H:He:Hel:Hell:Hello:Hello!:Hello!!}``
      * ![result image flashing text](https://i.imgur.com/rP3IOkK.gif)
    * ``{animate:flash:-:--:---:----:-----:40}``
    * ``<{animate:flash:#FFFD00:green:blue:20}>Color Flashing Text!</{animate:flash:#FFFD00:green:blue:20}> White Text!``
      * ![result image flashing colors](https://i.imgur.com/nWrKkzi.gif)

### Pulsing Text Color
* This is used to pulse the color of text, calculating the in-between colors for a smooth transition. The ticks provided is the time it takes to transition colors. If tick speed is not provided, it will default to 10.
* Syntax/Usage: ``{animate:pulse:colors...:ticks}`` (ticks optional)
  * Meant for use inside of MiniMessage color/gradient tags, i.e. to replace ``color`` in ``<color>`` with an animation
  * Ex:
    * ``<{animate:pulse:red:white:blue:20}>Color Pulse Text!``
    * ``<{animate:pulse:red:white}>Test</{animate:pulse:red:white}><{animate:pulse:white:red}>Inverted Test``
      * ![result image pulsing color text](https://i.ibb.co/SxhBmGt/color-pulse.gif)
    * ``<gradient:white:{animate:pulse:#FF1A00:green}>|||||||||||||||||||||||||||``

### Scrolling Gradient
* This animation can be used to give gradients an infinite scrolling effect. The value provided is the percent to increment the gradient forwards each tick. If no increment value is provided, 0.1 (10%) will be used. Acceptable increment values are 0.00-1.00, with 0.00 being not moving, and 1.00 being maximum speed. (values close to 1.00 will probably be too fast to be useful)
* Syntax/Usage: ``{animate:scroll:increment}`` (increment optional)
  * Meant for use inside of MiniMessage gradient tags as the phase, i.e. ``phase`` in ``<gradient:colors...:phase>``
  * Ex:
    * ``<gradient:green:blue:green:{animate:scroll}>|||||||||||||||||||||||||||||||||||||||||``
    * ``<gradient:white:red:{animate:scroll:0.01}>|||||||||||||||||||||||||||||||||||||||||``
    * ``<gradient:red:yellow:{animate:scroll:0.05}>|||||||||||||||||||||||||||||||||||||||||``
      * ![result image scrolling gradient](https://i.ibb.co/gSLDGZM/gradient-scroll.gif)

### Scrolling Text
* This animation will take a long text and scroll through it with a defined "window" size, which is the amount of characters showed from the text at a time. It also takes an optional ticks value for the animation speed, defaulting to 4.
* Syntax/Usage: ``{animate:scrolltext:Text to scroll:windowSize:ticks}`` (ticks optional)
  * Ex:
    * ``<blue>-| <white>{animate:scrolltext:Hello there this is some very long text being displayed in a scrolling window!! =):20:2}</white> |-``
      * ![result image scrolling text](https://i.ibb.co/sP63ZdF/scrolltext.gif)

### Typing Text
* This animation will take text and type it out letter by letter. There is an optional ticks value which sets the delay between each letter, defaulting to 6.
* Syntax/Usage: ``{animate:type:Text to type:ticks}`` (ticks optional)
  * Ex:
    * ``{animate:type:This is a test... typing...:6}``
      * ![result image typing text](https://i.ibb.co/dDDbwmK/typing.gif)

### Random Text Color
* This animation will create a [Flashing Text](#flashing-text) or [Pulsing Text Color](#pulsing-text-color) animation with randomized colors. If tick speed is not provided it will default to 10.
* Syntax/Usage: ``{animate:randomcolor:flash/pulse:ticks}`` (ticks optional)
  * Ex:
    * ``<{animate:randomcolor:pulse:20}>||||||||||||||||||||||||||||||||||||||||||||||||||||||||``
      * ![result image random color pulse](https://i.ibb.co/s2NBQ0N/randompulse.gif)
    * ``<{animate:randomcolor:flash:8}>||||||||||||||||||||||||||||||||||||||||||||||||||||||||``
      * ![result image random color flash](https://i.ibb.co/f1QGnjm/randomflash.gif)
  * Tip: add extra unused data to get more than one random color, i.e.
    * ``<{animate:randomcolor:pulse:20}>|||||||||||||||||||||<{animate:randomcolor:pulse:20:useless}>||||||||||||||||||||``
      * ![result image random 2 color pulse](https://i.ibb.co/mym66Ns/2randompulse.gif)