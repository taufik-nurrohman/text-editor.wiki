### Initiation

~~~ .javascript
var myEditor = new Editor(elem); // `elem` refers to a `<textarea>` element
~~~

#### Getting the Text Area Element

~~~ .javascript
var foo = myEditor.area; // return the `<textarea>` element

foo.onkeydown = function() {
    // do something...
};
~~~

#### Getting User Key Input Value

~~~ .javascript
foo.onkeydown = function(e) {
    alert(myEditor.key(e));
};
~~~

##### Check User Key Input Value

~~~ .javascript
foo.onkeydown = function(e) {
    alert(myEditor.key(e, 'f')); // is it `F` ?
};
~~~

#### Getting the Selected Text Data

~~~ .javascript
var data = myEditor.selection();
~~~

##### Getting the Selected Text String

~~~ .javascript
alert(data.value);
~~~

##### Getting the Selected Text Selection Start

~~~ .javascript
alert(data.start);
~~~

##### Getting the Selected Text Selection End

~~~ .javascript
alert(data.end);
~~~

##### Getting All Available Text Before Selected Text

~~~ .javascript
alert(data.before);
~~~

##### Getting All Available Text After Selected Text

~~~ .javascript
alert(data.after);
~~~

#### Select Portion of Text Indirectly (Without `select` Event)

~~~ .javascript
// Example => start: 7, end: 26
myEditor.select(7, 26);
~~~

##### Move Caret Position

~~~ .javascript
// Shortcut for `myEditor.select(7, 7)`
myEditor.select(7);
~~~

##### Select Previous Selection After Blur Event

~~~ .javascript
myEditor.select();
~~~

#### Replace Portion of Selected Text with Something

~~~ .javascript
myEditor.replace(/foo/g, 'bar');
~~~

#### Replace Selected Text with Something/Insert Something After Cursor

~~~ .javascript
myEditor.insert('Hello!');
~~~

#### Wrap Selected Text with Something

~~~ .javascript
myEditor.wrap('<strong>', '</strong>');
~~~

#### Indent Selected Text with Something

~~~ .javascript
myEditor.indent('\t');
~~~

#### Outdent Selected Text from Something

~~~ .javascript
myEditor.outdent('\t');
~~~

#### Undo from Previous Action

~~~ .javascript
myEditor.undo();
~~~

#### Redo from Previous Undo

~~~ .javascript
myEditor.redo();
~~~

#### Call the Available History Data

~~~ .javascript
var historyData = myEditor.callHistory(2); // `2` refers to history index
~~~

##### Call the History Value

~~~ .javascript
alert(historyData.value); // Get the history value
~~~

##### Call the Selection Position History

~~~ .javascript
alert(historyData.start); // Get the selection start history
alert(historyData.end); // Get the selection end history
~~~

#### Update the History Data

~~~ .javascript
myEditor.updateHistory();
~~~

#### Callback

~~~ .javascript
myEditor.select(7, 26, function() {
    alert('Selected!');
});

myEditor.select(7, function() {
    alert('Moved!');
});

myEditor.select(7, true); // shortcut for `myEditor.select(7, function() { myEditor.updateHistory() })`
myEditor.select(7, 21, true); // shortcut for `myEditor.select(7, 21, function() { myEditor.updateHistory() })`
~~~

~~~ .javascript
myEditor.replace(/foo/g, 'bar', function() {
    alert('Replaced!');
});
~~~

~~~ .javascript
myEditor.insert('Hello!', function() {
    alert('Inserted!');
});
~~~

~~~ .javascript
myEditor.wrap('<strong>', '</strong>', function() {
    alert('Wrapped!');
});
~~~

~~~ .javascript
myEditor.indent('\t', function() {
    alert('Indented!');
});
~~~

~~~ .javascript
myEditor.outdent('\t', function() {
    alert('Outdented!');
});
~~~