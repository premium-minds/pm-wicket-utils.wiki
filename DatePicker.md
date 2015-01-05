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
    final BootstrapDatepicker begin = new BootstrapDatepicker("beginDate");
    begin.add(new DateTextField("beginTextField", Model.of(DateTime.now().minusMonths(6).toDate())));
    bla bla
```

## Customization

It's a bare component. :D