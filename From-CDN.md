for static pages , without NPM or ES6 support you may use Dante from the distributed files.

### Extample:

```html
<!DOCTYPE html>
  <html>
  <head>

    <script src="https://cdn.jsdelivr.net/npm/Dante2@0.4.4/dist/DanteStyles.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/Dante2@0.4.4/dist/dante-vendors.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/Dante2@0.4.4/dist/Dante2.min.js"></script>
    <script src="/assets/js/editor.js"></script>
    
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/Dante2@0.4.4/dist/DanteStyles.min.css">


    <title></title>
  </head>
  <body>

    <div id="editor"></div>

    <script type="text/javascript">
      
        var editor = new Dante({
          el: 'editor',
          spellcheck: true,
          disable_title: true,
          body_placeholder: 'Your Story'
        });

        editor.render()
    </script>

  </body>
</html>
```