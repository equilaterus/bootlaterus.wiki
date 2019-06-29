To use custom fonts include a [version of the Bootlaterus](https://github.com/equilaterus/bootlaterus/wiki/Theme-variations) that DOES NOT contain already modified fonts.

* Create your own CSS file.

* Add the following snippet:

```css

@import url('https://fonts.googleapis.com/css?family=Prompt');

.navbar, h1, h2, h3, h4, h5, h6  {
  font-family: 'Prompt' !important;
  font-weight: bold;
  text-transform: uppercase;
}
```

* Customize with your own fonts.

* Include the CSS file in your website.