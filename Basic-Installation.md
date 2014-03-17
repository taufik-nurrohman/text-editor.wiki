### Online Demos

* http://rawgithub.com/tovic/simple-text-editor-library/master/test.html
* http://rawgithub.com/tovic/simple-text-editor-library/master/html-text-editor.html
* http://rawgithub.com/tovic/simple-text-editor-library/master/markdown-text-editor.html
* http://rawgithub.com/tovic/simple-text-editor-library/master/toggle-wrapping.html
* http://rawgithub.com/tovic/simple-text-editor-library/master/custom-prompt.html
* http://rawgithub.com/tovic/simple-text-editor-library/master/auto-close-and-indent.html
* http://rawgithub.com/tovic/simple-text-editor-library/master/like-codemirror.html
* http://rawgithub.com/tovic/simple-text-editor-library/master/automatic-markdown-list-increment.html

### Instructions

Create a textarea element with some buttons:

    <textarea id="text-editor"></textarea>
    
    <button id="button-bold"><strong>B</strong></button>
    <button id="button-italic"><em>I</em></button>
    <button id="button-underline"><u>U</u></button>

Then include the library after it to start the initiation:

    ...
    <script src="js/library.js"></script>

Create some function with the [available method](Methods "Methods"):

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