## Core Features
**1. Automatically blur all (~95%) images, videos, iframes on a webpage**
- Blurs all img, video, iframe tags
- Blurs all div, span, a, i with an image as part of inline style background or background-url
- Does not blur HTML elements with an image as part of a CSS class _(pending feature)_

**2. Selectively unblur & reblur an image/video user is hovering over via Alt-K **
- Unblurs & reblurs most* img, video, iframe
- Unblurs & reblurs most*  div, span, a, i with an image as part of inline style background or background-url
- Does not unblur/reblur HTML elements with an image as part of a CSS class _(pending feature)_
- *Does not unblur/reblur an HTML element if it is a subchild of the hovered element _(bug)_

**3. Turn Tahir on & off as needed**

**4. Customize blur settings**
- Modify blur elements (image, bg image, video, iframe) `[note: bg image refers are html elements w/ inline images (see above)]`
- Modify blur amount
- Modify if grayscale blur

## Desktop Browser Support
* **Chrome:** Yes
* **Firefox:** Yes
* **Safari:** No
* **Brave:** No

## Mobile Browser Support
Tahir is only available on Firefox Android, however this is untested & seems to have performance issues. 

## Internationalization (Languages)
* **English:** Yes
* **Arabic:** No
* **Turkish:** No
* **Bengali:** No
* **Urdu:** No
* **Malay:** No