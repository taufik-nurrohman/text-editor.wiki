### Initiation

~~~ .javascript
var myEditor = new Editor(elem); // `elem` refers to a `<textarea>` element
~~~

#### Get Text Area Element

~~~ .javascript
var foo = myEditor.area; // return the `<textarea>` element

foo.onkeydown = function() {
    // do something...
};
~~~

#### Get User Key Input Value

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

#### Get Selected Text Data

~~~ .javascript
var data = myEditor.selection();
~~~

##### Get Selected Text String

~~~ .javascript
alert(data.value);
~~~

##### Get Selected Text Selection Start

~~~ .javascript
alert(data.start);
~~~

##### Get Selected Text Selection End

~~~ .javascript
alert(data.end);
~~~

##### Get All Available Text Before Selected Text

~~~ .javascript
alert(data.before);
~~~

##### Get All Available Text After Selected Text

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

##### Re&ndash;Select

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

#### Call History Data

~~~ .javascript
var historyData = myEditor.callHistory(2); // `2` refers to history index
~~~

##### Get History Value

~~~ .javascript
alert(historyData.value); // Get the history value
~~~

##### Get Selection Position History

~~~ .javascript
alert(historyData.start); // Get the selection start history
alert(historyData.end); // Get the selection end history
~~~

#### Update History Data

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