## Components

<dl>
<dt><a href="#module_m-accordion">m-accordion</a></dt>
<dd><p>AMP Accordion. Allows you to create &quot;accordions&quot; in emails</p>
</dd>
<dt><a href="#module_m-accordion-body">m-accordion-body</a></dt>
<dd><p>AMP Body of an Accordion Section. Allows you to create the body of a section in an &quot;accordion.&quot;</p>
</dd>
<dt><a href="#module_m-accordion-section">m-accordion-section</a></dt>
<dd><p>AMP Section of an Accordion. Allows you to create a section in an &quot;accordion.&quot;</p>
</dd>
<dt><a href="#module_m-accordion-title">m-accordion-title</a></dt>
<dd><p>AMP Title of an Accordion Section. Allows you to create a clickable section heading in the &quot;accordion&quot; that expands or collapses the content of the section</p>
</dd>
<dt><a href="#module_m-carousel">m-carousel</a></dt>
<dd><p>AMP Carousel. Allows you to create carousels of images and content inside the email</p>
</dd>
<dt><a href="#module_m-form">m-form</a></dt>
<dd><p>AMP form. Allows you to create forms in an email
 When saving an email in Ampier, the action attribute will be generated and substituted automatically
 <p>When using various fields (input, select, textarea), you can assign special attributes to them. These will help while saving the code in Ampier</p>
 <p>- The data-title attribute allows you to set the Title of the field (used when displaying data)  </p>
 <p>- Setting the value of the data-required attribute to ‘1’ will allow you to specify that the field is required.  </p>
 <p>Use data-amp-attributes for apply amp-bind states, E.g.: <pre>data-amp-hidden="mystate == 1"</pre></p></p>
</dd>
<dt><a href="#module_m-form-error">m-form-error</a></dt>
<dd><p>Allows you to display a validation error message when a form is submitted.
Can only be nested within an m-form
Supports output patterns with double square brackets</p>
</dd>
<dt><a href="#module_m-form-success">m-form-success</a></dt>
<dd><p>Displays a form success message.
Can only be nested within an m-form
Supports output patterns with double square brackets</p>
</dd>
<dt><a href="#module_m-list">m-list</a></dt>
<dd><p>AMP list. The amp-list component fetches dynamic content from a CORS JSON endpoint. The response from the endpoint contains data, which is rendered in the specified template.</p>
</dd>
<dt><a href="#module_m-template">m-template</a></dt>
<dd><p>Tag for using amp-mustache
The amp-mustache component alone cannot be used in TJML. For it to work correctly, pick the m-template where necessary.
To insert dynamic elements, use double square brackets <pre> [[]] </pre> instead of curly brackets <pre> {{}} </pre></p>
</dd>
<dt><a href="#module_m-timeago">m-timeago</a></dt>
<dd><p>Tag for using amp-timeago
Provides fuzzy timestamps by formatting dates as time ago (for example, 3 hours ago).</p>
</dd>
<dt><a href="#module_m-body">m-body</a></dt>
<dd><p>The overall wrapping of the entire email. The tag is required and can be used in the email only once.</p>
</dd>
<dt><a href="#module_m-box">m-box</a></dt>
<dd><p>Stacking blocks. Can only be used inside m-boxes</p>
</dd>
<dt><a href="#module_m-boxes">m-boxes</a></dt>
<dd><p>Wrapping for stacking blocks, can only contain m-box elements</p>
</dd>
<dt><a href="#module_m-button">m-button</a></dt>
<dd><p>Button</p>
</dd>
<dt><a href="#module_m-column">m-column</a></dt>
<dd><p>Non-stacking block. (similar to a table cell). Can only be used inside an m-row element</p>
</dd>
<dt><a href="#module_m-head">m-head</a></dt>
<dd><p>Specifies the preheader parameters. Can contain a style tag with the description of styles.</p>
</dd>
<dt><a href="#module_m-img">m-img</a></dt>
<dd><p>Adds an image.</p>
</dd>
<dt><a href="#module_m-padding">m-padding</a></dt>
<dd><p>Creates a vertical indent</p>
</dd>
<dt><a href="#module_m-row">m-row</a></dt>
<dd><p>Wraps non-stacking blocks (similar to a table row). Can only contain m-column elements</p>
</dd>
<dt><a href="#module_m-separator">m-separator</a></dt>
<dd><p>Separator (a horizontal line)</p>
</dd>
<dt><a href="#module_m-style">m-style</a></dt>
<dd><p>Hosts your own styles, similar to the style tag</p>
</dd>
<dt><a href="#module_m-text">m-text</a></dt>
<dd><p>Adds text or link. Can contain regular html tags, e.g., &lt;a&gt;, &lt;b&gt;, etc.</p>
</dd>
<dt><a href="#module_m-wrap">m-wrap</a></dt>
<dd><p>Wraps any element. Allows you to limit the width, set the background color or background image</p>
</dd>
<dt><a href="#module_tj-ui">tj-ui</a></dt>
<dd><p>The tag is required and contains only an m-body. Forms the framework interface</p>
</dd>
</dl>

<a name="module_m-accordion"></a>

## m-accordion
AMP Accordion. Allows you to create "accordions" in emails

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [animate] | <code>Boolean</code> | Animated folding and unfolding of sections |
| [expand-single-section] | <code>Number</code> | Expands a single section |

**Example**
```js
<m-accordion animate expand-single-section>
	<m-accordion-section expanded>
		<m-accordion-title>Title1</m-accordion-title>
		<m-accordion-body>
			content1
		</m-accordion-body>
	</m-accordion-section>
	<m-accordion-section>
		<m-accordion-title>Title2</m-accordion-title>
		<m-accordion-body>
			content2
		</m-accordion-body>
	</m-accordion-section>
	<m-accordion-section>
		<m-accordion-title>Title3</m-accordion-title>
		<m-accordion-body>
			content3
		</m-accordion-body>
	</m-accordion-section>
</m-accordion>
```
<a name="module_m-accordion-body"></a>

## m-accordion-body
AMP Body of an Accordion Section. Allows you to create the body of a section in an "accordion."

**Example**
```js
<m-accordion>
	<m-accordion-section>
		<m-accordion-title>Title</m-accordion-title>
		<m-accordion-body>
			content
		</m-accordion-body>
	</m-accordion-section>
</m-accordion>
```
<a name="module_m-accordion-section"></a>

## m-accordion-section
AMP Section of an Accordion. Allows you to create a section in an "accordion."

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [expanded] | <code>Boolean</code> | display opened by default (works only in the amp version of the letter) |

**Example**
```js
<m-accordion>
	<m-accordion-section expanded>
		<m-accordion-title>Title</m-accordion-title>
		<m-accordion-body>
			content
		</m-accordion-body>
	</m-accordion-section>
</m-accordion>
```
<a name="module_m-accordion-title"></a>

## m-accordion-title
AMP Title of an Accordion Section. Allows you to create a clickable section heading in the "accordion" that expands or collapses the content of the section

**Example**
```js
<m-accordion>
	<m-accordion-section>
		<m-accordion-title>Title</m-accordion-title>
		<m-accordion-body>
			content
		</m-accordion-body>
	</m-accordion-section>
</m-accordion>
```
<a name="module_m-carousel"></a>

## m-carousel
AMP Carousel. Allows you to create carousels of images and content inside the email

**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| [width] | <code>Number</code> | <code>600</code> | Carousel width. Must be set in pixels |
| [height] | <code>Number</code> | <code>300</code> | Carousel height. Must be set in pixels |
| [layout] | <code>String</code> | <code>responsive</code> | The layout of the carousel. Allowed values:  fill, fixed, fixed-height, flex-item, intrinsic, nodisplay, responsive |
| [type] | <code>String</code> | <code>slides</code> | Carousel type (slides|carousel) |
| [loop] | <code>Boolean</code> |  | Carousel loop |
| [autoplay] | <code>Boolean</code> |  | Carousel autoplay: the slides advance without user interaction |
| [delay] | <code>Number</code> | <code>5000</code> | Autoplay time |

**Example**
```js
<m-carousel width="600" height="350">
   <m-img src="img/img1.png" width="100%" height="350" alt=""></m-img>
   <m-img src="img/img2.png" width="100%" height="350" alt=""></m-img>
   <m-img src="img/img3.png" width="100%" height="350" alt=""></m-img>
</m-carousel>
```
<a name="module_m-form"></a>

## m-form
AMP form. Allows you to create forms in an email
When saving an email in Ampier, the action attribute will be generated and substituted automatically
 <p>When using various fields (input, select, textarea), you can assign special attributes to them. These will help while saving the code in Ampier</p>
 <p>- The data-title attribute allows you to set the Title of the field (used when displaying data)  </p>
 <p>- Setting the value of the data-required attribute to ‘1’ will allow you to specify that the field is required.  </p>
 <p>Use data-amp-attributes for apply amp-bind states, E.g.: <pre>data-amp-hidden="mystate == 1"</pre></p>

**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| [action] | <code>string</code> | <code>&quot;create&quot;</code> | Form submission address. If set to ‘create’, the form will be created when the campaign is saved in Ampier |
| [id] | <code>string</code> | <code>&quot;rand()&quot;</code> | Specifies the state of the form. Upon successful submission, the state changes to ‘true’, which can be used to hide the form |
| [on] | <code>string</code> | <code>&quot;submit-success: AMP.setState({formId: true})&quot;</code> | AMP event handler. If set or generated automatically, the ID of the m-form element will be substituted for formId |
| [data-title] | <code>string</code> |  | Used to name a form component when saved in Ampier |

**Example**
```js
<m-form action="https://ampier.io/amp/post/123?key=mykey&format=json">
   ...
</m-form>
```
<a name="module_m-form-error"></a>

## m-form-error
Allows you to display a validation error message when a form is submitted.
Can only be nested within an m-form
Supports output patterns with double square brackets

**Example**
```js
<m-form>
 <m-form-error>[[#error]]incorrect <b>[[title]]</b><br />[[/error]]</m-form-error>
</m-form>
```
**Example**
```js
<m-form>
 <m-form-error></m-form-error>
</m-form>
```
<a name="module_m-form-success"></a>

## m-form-success
Displays a form success message.
Can only be nested within an m-form
Supports output patterns with double square brackets

**Example**
```js
<m-form>
 <m-form-success>Thanks you for submit<br /> [[success]]</m-form-success>
</m-form>
```
**Example**
```js
<m-form>
 <m-form-success></m-form-success>
</m-form>
```
<a name="module_m-list"></a>

## m-list
AMP list. The amp-list component fetches dynamic content from a CORS JSON endpoint. The response from the endpoint contains data, which is rendered in the specified template.

**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| src | <code>string</code> |  | URL of list data |
| [data-title] | <code>string</code> |  | Used to name a form component when saved in Ampier |
| [max-items] | <code>number</code> |  | Maximum of items will be shown |
| [layout] | <code>string</code> | <code>&quot;fill&quot;</code> | Layout type (fill | fixed | fixed-height | flex-item | nodisplay | responsive) |
| [width] | <code>number</code> |  | width in px |
| [height] | <code>number</code> |  | height in px |

**Example**
```js
<m-list src="https://ampier.io/amp/get/123?key=mykey&format=json" max-items="3">
   <div>[[comment]]</div>
</m-list>
```
<a name="module_m-template"></a>

## m-template
Tag for using amp-mustache
The amp-mustache component alone cannot be used in TJML. For it to work correctly, pick the m-template where necessary.
To insert dynamic elements, use double square brackets <pre> [[]] </pre> instead of curly brackets <pre> {{}} </pre>

**Example**
```js
<m-template>
  	<div class="comment_item_author">
  	 <span>[[author]]</span>  [[time]]
  	</div>
  	<div class="comment_item_txt">
  	  [[comment]]
  	</div>
</m-template>
```
<a name="module_m-timeago"></a>
## m-timeago
Tag for using amp-timeago
Provides fuzzy timestamps by formatting dates as time ago (for example, 3 hours ago).

**Properties**

| Name | Type | Default | Description                                                                                |
| --- | --- | --- |--------------------------------------------------------------------------------------------|
| datetime | <code>string</code> |  | The required datetime attribute sets the date and time. The value must be an ISO datetime. |
| [locale] | <code>string</code> | <code>&quot;en&quot;</code> | Add the locale attribute and specify one of the following values to chance the local.                                                                              |
| [cutoff] | <code>string</code> |  | The layout of the carousel. Allowed values:  fill, fixed, fixed-height, flex-item, intrinsic, nodisplay, responsive                                                                      |


**Example**
```js
<m-timeago datetime="2024-09-30T01:00:00Z">some text for html</m-timeago>
```

<a name="module_m-body"></a>

## m-body
The overall wrapping of the entire email. The tag is required and can be used in the email only once.

**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| [bgcolor] | <code>string</code> | <code>&quot;#ffffff&quot;</code> | The background color of the entire email |
| [color] | <code>string</code> | <code>&quot;#000000&quot;</code> | Text color |
| [font-family] | <code>string</code> | <code>&quot;Verdana, Arial, Helvetica, sans-serif&quot;</code> | Default font family |
| [font-size] | <code>string</code> | <code>&quot;14px&quot;</code> | Default font size |
| [line-height] | <code>string</code> | <code>&quot;normal&quot;</code> | Default line height |

**Example**
```js
<m-body bgcolor="#F2F5F8" font-family="Helvetica, Arial, Tahoma, sans-serif" font-size="17px" line-height="normal">
  some tjml code
</body>
```
<a name="module_m-box"></a>

## m-box
Stacking blocks. Can only be used inside m-boxes

**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| [align] | <code>string</code> | <code>&quot;center&quot;</code> | Horizontal alignment. Can be **left / right / center** |
| [valign] | <code>string</code> | <code>&quot;top&quot;</code> | Vertical alignment. Can be **top / bottom / middle** |
| [width] | <code>string</code> | <code>300</code> | Block width in px |

**Example**
```js
<m-boxes align="left" valign="middle">
 <m-box width="435" align="left">...</m-box>
 <m-box width="165" align="left">...</m-box>
</m-boxes>
```
<a name="module_m-boxes"></a>

## m-boxes
Wrapping for stacking blocks, can only contain m-box elements

**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| [align] | <code>string</code> | <code>&quot;center&quot;</code> | Horizontal alignment. Can be **left / right / center** |
| [valign] | <code>string</code> | <code>&quot;top&quot;</code> | Vertical alignment. Can be **top / bottom / middle** |
| [inverted] | <code>boolean</code> |  | Reverses the direction of block stacking. |
| [direction] | <code>string</code> |  | Deprecated |

**Example**
```js
<m-boxes align="left" valign="middle">
 <m-box width="435" align="left">...</m-box>
 <m-box width="165" align="left">...</m-box>
</m-boxes>
```
<a name="module_m-button"></a>

## m-button
Button

**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| [bold] | <code>Boolean</code> |  | Bold typeface |
| [color] | <code>string</code> | <code>&quot;#ffffff&quot;</code> | Text color |
| [bgcolor] | <code>string</code> |  | Button color |
| [background] | <code>string</code> |  | Background image |
| [border-radius] | <code>string</code> |  | Button rounding radius |
| [border-color] | <code>string</code> |  | Border color |
| [border-width] | <code>string</code> |  | Border width |
| [border-style] | <code>string</code> |  | Border style (solid|dashed|dotted) |
| [border] | <code>string</code> |  | Border width, style and color 1px solid #000000 |
| [href] | <code>string</code> | <code>&quot;#&quot;</code> | URL |
| [height] | <code>string</code> | <code>58</code> | Button height in px |
| [width] | <code>string</code> | <code>&quot;100%&quot;</code> | Button width in px or percents |
| [font-family] | <code>string</code> | <code>&quot;Verdana, Arial, Helvetica, sans-serif&quot;</code> | Font family |
| [font-size] | <code>string</code> | <code>&quot;14px&quot;</code> | Font size in px or pt |
| [on] | <code>string</code> |  | AMP event handler |

**Example**
```js
<m-button href="https://ampier.io" height="40" width="250" bgcolor="#7C1BB7">Button</m-button>
```
<a name="module_m-column"></a>

## m-column
Non-stacking block. (similar to a table cell). Can only be used inside an m-row element

**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| [align] | <code>string</code> | <code>&quot;center&quot;</code> | Horizontal alignment. Can be left | right | center |
| [valign] | <code>string</code> | <code>&quot;top&quot;</code> | Vertical alignment. Can be top | bottom | middle |
| [bgcolor] | <code>string</code> |  | Background color |
| [width] | <code>string</code> |  | Block width in px or percents |
| [height] | <code>string</code> |  | Block height in px |
| [border] | <code>string</code> |  | Border properties, e.g.,  #cccccc 2px solid |
| [border-top] | <code>string</code> |  | Border top properties, e.g.,#cccccc 2px solid |
| [border-right] | <code>string</code> |  | Border right properties, e.g.,  #cccccc 2px solid |
| [border-bottom] | <code>string</code> |  | Border bottom properties. E.G.:  #cccccc 2px solid |
| [border-left] | <code>string</code> |  | Border left properties, e.g.,  #cccccc 2px solid |
| [border-radius] | <code>string</code> |  | Rounding radius |
| [padding] | <code>string</code> |  | Padding. Can be set by 1 to 4 parameters in px, according to the CSS standard |

**Example**
```js
<m-row>
  <m-column width="60" valign="middle">Col1</m-column>
  <m-column align="right">Col2</m-column>
</m-row>
```
<a name="module_m-head"></a>

## m-head
Specifies the preheader parameters. Can contain a style tag with the description of styles.

**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| [preheader] | <code>string</code> |  | Preheader text |
| [short-preheader] | <code>boolean</code> | <code>false</code> | Use short preheader |

**Example**
```js
<m-head preheader="my preheader" short-preheader></m-head>
```
<a name="module_m-img"></a>

## m-img
Adds an image.

**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| src | <code>string</code> |  | Source image URL |
| width | <code>string</code> |  | Image width |
| [height] | <code>string</code> |  | Image height |
| [alt] | <code>string</code> |  | Alt text — the text that the user will see if the image is not displayed |
| [title] | <code>string</code> |  | Title text |
| [href] | <code>string</code> |  | If the attribute is set, the image will turn into a link |
| [border-radius] | <code>string</code> |  | Rounding radius |
| [inline] | <code>Boolean</code> |  | Display the image inline |
| [font-family] | <code>string</code> | <code>&quot;Verdana, Arial, Helvetica, sans-serif&quot;</code> | Font family for alt texts |
| [font-size] | <code>string</code> | <code>&quot;14px&quot;</code> | Font size for alt texts |
| [color] | <code>string</code> | <code>&quot;#000000&quot;</code> | Font color for alt texts |

**Example**
```js
<m-img src="img/logo.png" href="https://ampier.io" width="100" height="60" alt="logo"></m-img>
```
<a name="module_m-padding"></a>

## m-padding
Creates a vertical indent

**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| [size] | <code>Number</code> | <code>10</code> | Vertical indent size in px |

**Example**
```js
<m-padding size="15"></m-padding>
```
<a name="module_m-row"></a>

## m-row
Wraps non-stacking blocks (similar to a table row). Can only contain m-column elements

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| width | <code>string</code> | The width. Can be specified as pixels or percentages |

**Example**
```js
<m-row>
  <m-column width="60" valign="middle">Col1</m-column>
  <m-column align="right">Col2</m-column>
</m-row>
```
<a name="module_m-separator"></a>

## m-separator
Separator (a horizontal line)

**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| [size] | <code>Number</code> | <code>1</code> | line weight |
| [color] | <code>string</code> | <code>&quot;#E2E3ED&quot;</code> | line color |
| [padding] | <code>Number</code> | <code>10</code> | the indent size before and after the line |

**Example**
```js
<m-separator size="2" color="#cccccc" padding="15"></m-separator>
```
<a name="module_m-style"></a>

## m-style
Hosts your own styles, similar to the style tag

**Example**
```js
<m-head><m-style>
.myclass{
  padding: 10px;
  width: 100%;
  background: #cccccc;
}
</m-style></m-head>
```
<a name="module_m-text"></a>

## m-text
Adds text or link. Can contain regular html tags, e.g., &lt;a&gt;, &lt;b&gt;, etc.

**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| [bold] | <code>Boolean</code> |  | Bold typeface |
| [text-decoration] | <code>string</code> | <code>&quot;none&quot;</code> | Underlined text |
| [color] | <code>string</code> | <code>&quot;#000000&quot;</code> | Text color |
| [href] | <code>string</code> |  | A link. If the attribute is specified, the text will be a link |
| [font-family] | <code>string</code> | <code>&quot;Verdana, Arial, Helvetica, sans-serif&quot;</code> | Font family |
| [font-size] | <code>string</code> | <code>&quot;14px&quot;</code> | Font size in px or pt |
| [line-height] | <code>string</code> | <code>&quot;140%&quot;</code> | Line height in px or percents |

**Example**
```js
<m-text bold color="#cccccc" font-size="12px">Lorem ipsum sit dolar</m-text>
```
**Example**
```js
<m-text href="https://ampier.io" color="#0000cc">some link</m-text>
```
**Example**
```js
<m-text color="#cccccc">text with some <a href="#" style="color:#0000cc">link</a></m-text>
```
<a name="module_m-wrap"></a>

## m-wrap
Wraps any element. Allows you to limit the width, set the background color or background image

**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| [width] | <code>string</code> | <code>&quot;100%&quot;</code> | Block width in px or percents |
| [height] | <code>string</code> |  | Block height in px |
| [outlook-width] | <code>string</code> |  | Allows you to set a custom width for Outlook (used for widescreen emails) |
| [align] | <code>string</code> | <code>&quot;center&quot;</code> | Horizontal alignment. Can be left | right | center |
| [valign] | <code>string</code> |  | Vertical alignment. Can be top | bottom | middle |
| [padding] | <code>string</code> |  | Padding. Can be set by 1 to 4 parameters in px, according to the CSS standard |
| [bgcolor] | <code>string</code> |  | Background color |
| [border] | <code>string</code> |  | Border properties, e.g., #cccccc 2px solid |
| [border-top] | <code>string</code> |  | Border top properties, e.g., #cccccc 2px solid |
| [border-right] | <code>string</code> |  | Border right properties, e.g., #cccccc 2px solid |
| [border-bottom] | <code>string</code> |  | Border bottom properties, e.g., #cccccc 2px solid |
| [border-left] | <code>string</code> |  | Border left properties, e.g., #cccccc 2px solid |
| [border-radius] | <code>string</code> |  | Rounding radius |
| [box-shadow] | <code>string</code> |  | Box shadow |
| [background-image] | <code>string</code> |  | Background image |
| [outlook-background-image] | <code>string</code> |  | Allows you to set a custom background image for Outlook and Lotus (used for widescreen emails) |
| [background-position] | <code>string</code> |  | Background image position (Lotus and Outlook will ignore this attribute) |

**Example**
```js
<m-wrap width="600" bgcolor="#ccffff" align="center">
  ...
</m-wrap>
```
**Example**
```js
<m-wrap width="1000" outlook-width="700" background-image="img/bg.png" outlook-background-image="img/bg_out.png">
  ...
</m-wrap>
```
<a name="module_tj-ui"></a>

## tj-ui
The tag is required and contains only an m-body. Forms the framework interface

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [pixel-perfect] | <code>string</code> | The URL to the email mockup image for testing in the Pixel Perfect mode. |
| [theme] | <code>string</code> | dark or light theme of UI. System theme used by default |
