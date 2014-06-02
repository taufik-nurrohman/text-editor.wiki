### Initiation

``` .javascript
var myEditor = new Editor(elem); // `elem` refer to a textarea element
```

#### Getting the Text Area Element

``` .javascript
var foo = myEditor.area; // return the textarea element

foo.onkeydown = function() {
    // do something...
};
```

#### Getting the Selected Text Data

``` .javascript
var data = myEditor.selection();
```

##### Getting the Selected Text String

``` .javascript
alert(data.value);
```

##### Getting the Selected Text Selection Start

``` .javascript
alert(data.start);
```

##### Getting the Selected Text Selection End

``` .javascript
alert(data.end);
```

##### Getting All Available Text Before Selected Text

``` .javascript
alert(data.before);
```

##### Getting All Available Text After Selected Text

``` .javascript
alert(data.after);
```

#### Select Portion of Text Indirectly (Without Select Event)

``` .javascript
// Example => start: 7, end: 26
myEditor.select(7, 26);
```

#### Replace Portion of Selected Text with Something

``` .javascript
myEditor.replace(/foo/g, "bar");
```

#### Replace Selected Text with Something/Insert Something After Cursor

``` .javascript
myEditor.insert('Hello!');
```

#### Wrap Selected Text with Something

``` .javascript
myEditor.wrap('<strong>', '</strong>');
```

#### Indent Selected Text with Something

``` .javascript
myEditor.indent('\t');
```

#### Outdent Selected Text from Something

``` .javascript
myEditor.outdent('\t');
```

#### Undo from Previous Action

``` .javascript
myEditor.undo();
```

#### Redo from Previous Undo

``` .javascript
myEditor.redo();
```

#### Call the Available History Data

``` .javascript
var historyData = myEditor.callHistory(2); // `2` refer to history index
```

##### Call the History Value

``` .javascript
alert(historyData.value); // Get the history value
```

##### Call the History Selection Text

``` .javascript
alert(historyData.selectionStart); // Get the history selection start
alert(historyData.selectionEnd); // Get the history selection end
```

#### Update the History Data

``` .javascript
myEditor.updateHistory();
```