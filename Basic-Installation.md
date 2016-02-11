### Online Demos

* https://rawgit.com/tovic/simple-text-editor-library/master/examples/test.html
* https://rawgit.com/tovic/simple-text-editor-library/master/examples/html-text-editor.html
* https://rawgit.com/tovic/simple-text-editor-library/master/examples/markdown-text-editor.html
* https://rawgit.com/tovic/simple-text-editor-library/master/examples/toggle.html
* https://rawgit.com/tovic/simple-text-editor-library/master/examples/custom-prompt.html
* https://rawgit.com/tovic/simple-text-editor-library/master/examples/auto-close-and-indent.html
* https://rawgit.com/tovic/simple-text-editor-library/master/examples/like-codemirror.html
* https://rawgit.com/tovic/simple-text-editor-library/master/examples/auto-list-increment.html

### Instructions

Create a textarea element with some buttons:

``` .html
<textarea id="text-editor"></textarea>
    
<button id="button-bold"><strong>B</strong></button>
<button id="button-italic"><em>I</em></button>
<button id="button-underline"><u>U</u></button>
```

Then include the editor library after it to start the initiation:

``` .html
...
<script src="js/editor.js"></script>
```

Create some function with the [available method](Methods "Methods"):

~~~ .html
...
<script>
var myEditor = new Editor(document.getElementById('text-editor'));
var myButton = {
    bold: document.getElementById('button-bold'),
    italic: document.getElementById('button-italic'),
    underline: document.getElementById('button-underline')
};

// Functioning the bold button
myButton.bold.onclick = function() {
    myEditor.wrap('<strong>', '</strong>');
};

// Functioning the italic button
myButton.italic.onclick = function() {
    myEditor.wrap('<em>', '</em>');
};

// Functioning the underline button
myButton.underline.onclick = function() {
    myEditor.wrap('<u>', '</u>');
};

</script>
~~~