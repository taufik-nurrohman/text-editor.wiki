### Initiation

    var myEditor = new Editor(elem); // `elem` refer to a textarea element

#### Getting the Text Area Element

    var foo = myEditor.area; // return the textarea element

    foo.onkeydown = function() {
        // do something...
    };

#### Getting the Selected Text Data

    var data = myEditor.selection();

##### Getting the Selected Text String

    alert(data.value);

##### Getting the Selected Text Selection Start

    alert(data.start);

##### Getting the Selected Text Selection End

    alert(data.end);

##### Getting All Available Text Before Selected Text

    alert(data.before);

##### Getting All Available Text After Selected Text

    alert(data.after);

#### Select Portion of Text Indirectly (Without Select Event)

    // Example => start: 7, end: 26
    myEditor.select(7, 26);

#### Replace Portion of Selected Text with Something

    myEditor.replace(/foo/g, "bar");

#### Replace Selected Text with Something/Insert Something After Cursor

    myEditor.insert('Hello!');

#### Wrap Selected Text with Something

    myEditor.wrap('<strong>', '</strong>');

#### Indent Selected Text with Something

    myEditor.indent('\t');

#### Outdent Selected Text from Something

    myEditor.outdent('\t');

#### Undo from Previous Action

    myEditor.undo();

#### Redo from Previous Undo

    myEditor.redo();

#### Call the Available History Data

    var historyData = myEditor.callHistory(2); // `2` refer to history index

##### Call the History Value

    alert(historyData.value); // Get the history value

##### Call the History Selection Text

    alert(historyData.selectionStart); // Get the history selection start
    alert(historyData.selectionEnd); // Get the history selection end

#### Update the History Data

    myEditor.updateHistory();