Preliminary design doc. Aimed at PHP-familiar devs who know their way around IS4C but not this version.

**File Structure**

Almost everything is moved into sub directories. Some will be covered in more depth below.

* ajax-callbacks: Largely what it sounds like. These PHP scripts are pulled via AJAX calls. They're currently used for parsing input, reading scale driver input, and most things that refreshing separate frames used to do (end.php, endorse.php, etc)
* cc-modules: Class-based system for processing gift cards, credit cards, etc. Not done yet in frame-less implementation but coming soon.
* gui-class-lib: Base classes for drawing stuff on the screen. These aren't really modular/swappable and are mostly for code re-use and make sure doctypes, CSS/JS includes, etc aren't forgotten.
* gui-modules: Implementations of the classes in gui-class-lib.
* install: Scripts for configuring the lane, creating database, and loading sample data
* js: Javascript, including JQuery.
* Magellan: The old VB-based scale driver
* NewMagellan: New C# (mono-compatible) scale driver. Definite work in progress.
* parser-class-lib: Collection of modules for processing user input.
* quickkeys: Touch screen keys. Not done yet in frame-less implementation and not currently a priority.

**Global Values**

* IS4C_PATH: This is the *relative* path to the top of IS4C. This is used to let IS4C reside in a sub-directory.
* IS4C_LOCAL: This is really just _SESSION. Long ago I was toying with the idea of using sqllite instead and wrote an abstraction layer so you could switch where data is actually stored. I wasn't happy with sqllite performance but don't see much point changing all the instances back to _SESSION.

**Writing a GUI module**

The constructor and print_page() functions in gui-class-lib/BasicPage.php are the heart of it. All descendent pages work pretty much the same way. The preprocess() function gets called first, typically to handle form and session data. If preprocess return false, nothing gets drawn. The most common use for this is setting a Location header and going to a different page. Otherwise, the print_page() function takes over. The two subclasses InputPage.php and NoInputPage.php just alter whether an input box is automatically included at the top of the page. The add_onload_commands() function can be called multiple times to stack javascript onload actions.

**Writing Parser modules**

Parse modules are divided into two sections: *preparse* and *parse*. They should all be derived from the base class Parser. Two arrays of parse modules are automatically built. Simply placing a module in the appropriate folder enables it. Note that the class name and file name should match.

Preparse modules are simpler. The check() function is called for every module, and if that function returns true the parse() function is called. *The input string is then changed to the parse() function's return value*. Preparse modules modify input for later down the chain. Quantity is a good example of a preparse module. If the input is "2*4011", the Quantity module will set an appropriate session variable to "2" and alter the input to be simply "4011".

Parse modules "finish" input processing, for lack of a better term. The check() function is called for each module in turn until one returns true. The parse() function is called for this module and input processing is now complete. No more modules will be tried.

The current implementation does parsing via AJAX calls. I've been happy with performance, and the background nature of the calls is convenient for taking care of tasks that used to be handled by refreshing various frames. To make this go, parse modules have to return a whole array of information (that's later converted to a JSON object). The default_json() function will create this array with sane default values, but it does add a little more complication than I'm totally happy with. Hopefully appropriate documentation will make it alright.

Parse modules return keyed arrays. The arrays have these keys:

* **main_frame**
Default: false.
If you want to change pages, set this to a URL. A string here takes top priority. The page changes and the rest of the return is ignored.

* **output**
Default: false.
If you want to write output to the current screen, put that output here. Should be a string of HTML typically.

* **target**
Default: ".baseHeight"
Determines where output will be placed on the page. Can be any valid JQuery selector.

* **redraw_footer**
Default: false
If set to true, the bottom of the page (total, you saved, etc) gets updated.

* **receipt**
Default: false
If set to a receipt type (full, cancelled, suspended, etc), a receipt is printed.

* **scale**
Default: false
If set, this input is used to re-draw the scale display.

* **retry**
Default: false
If set, the input is repeated in 700ms. This exists strictly to provide "wait for scale" without frames.

* **udpmsg**
Default: false
If set, the contents of this variable are streamed directly to the NewMagellan driver via UDP. This is more of an experiment. PHP isn't well suited to constantly listening for serial input, but there's no reason output to the scale driver can't be beamed directly instead of placed in a polled file.

**Writing Paycard Modules**

TODO. I'll fill this in when they're happily frame free.