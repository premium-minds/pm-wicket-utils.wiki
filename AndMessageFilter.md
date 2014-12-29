# AndMessageFilter

This feedback message filter matches messages that are matched by **all** the added filters (thus implementing a logical **AND** operation) — thus allowing one to flexibly compose existing filters.

## How to use

The filters to be composed can be provided in the constructor:

```java
IFeedbackMessageFilter filter = new AndMessageFilter(
     new ComponentFeedbackMessageFilter(someComponent),
     new ComponentFeedbackMessageFilter(someOtherComponent)
);
```

or they can be added (chaining supported):

```java
IFeedbackMessageFilter filter = new AndMessageFilter()
    .add(new ComponentFeedbackMessageFilter(someComponent))
    .add(new ComponentFeedbackMessageFilter(someOtherComponent));
```


## See also

[OrMessageFilter](OrMessageFilter)