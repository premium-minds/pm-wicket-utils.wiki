# Date Picker

This component creates an input field for a date.

## Example

The html code:

```html
    <div class="date" data-date-autoclose="true" 
            data-date-clear-btn="true" wicket:id="inputDate">
        <span class="add-on"></span>
        <input wicket:id="inputTextField" type="text"/>
    </div>
```

The java code:

```java
    BootstrapDatepicker input = new BootstrapDatepicker("inputDate");
    begin.add(new DateTextField("inputTextField", Model.of(DateTime.now())));
    add(input)
```

This initializes the date picker with today's date. 

## Customization

The code

```html
    data-date-clear-btn="true"
```
adds a clear button.