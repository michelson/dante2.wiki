### custom setup:

just include source styles and customize at your will

```scss
@charset "utf-8";

@import "publisher/scaffold";
@import "publisher/layout";

$tooltip-items: 5;
$debugger: false;


@charset "utf-8";

@import "dante/_variables";


/*$font-family-sans-serif:  "futura-pt", sans-serif;
$font-family-serif:       "adobe-garamond-pro", "adobe-garamond-pro", Georgia, serif;
$font-family-monospace:   $font-family-sans-serif; //'Space Mono', monospace;
*/
$dante-font-family-sans:  "futura-pt", sans-serif; //$font-family-sans-serif ;   //'jaf-bernino-sans', 'Open Sans', "Lucida Grande", "Lucida Sans Unicode", "Lucida Sans", Geneva, Verdana, sans-serif;
$dante-font-family-serif: "adobe-garamond-pro", "adobe-garamond-pro", Georgia, serif; //$font-family-serif; //'freight-text-pro', 'Merriweather', Georgia,Cambria, "Times New Roman", Times,serif;
$dante-font-family-mono:  $dante-font-family-sans; //$font-family-monospace; //Menlo, Monaco, Consolas, "Courier New", "Courier", monospace;

@import "dante/_utilities";
@import "dante/_scaffold";
////@import "dante/_fonts";
@import "overwrites/_dante_fonts";
//
@import "dante/_animations";
@import "dante/_post";
@import "dante/_icons";
@import "dante/_menu";
@import "dante/_tooltip";
@import "dante/_popover";
@import "dante/_graf";
@import "dante/_media";
@import "dante/_caption";
@import "dante/_needsorder";
@import "dante/blame";
@import "draft";
//
@import "dante/debug";

//@import "dante";

//@import "publisher/dante-editor";

.postContent {
  font-size: 20px;
}

@media screen and (min-width: 1200px) {
  .postArticle {
      margin-top: 34px !important;
  }
}
```