# ExactErrorLevelFeedbackMessageFilter

This feedback message filter performs an **exact** match according to the provided error level. Such behavior differs from Wicket's `ErrorLevelFeedbackMessageFilter`, which filters messages with an error level greater than or equal to the provided error level.

## How to use

```java
IFeedbackMessageFilter errorFilter =
  new ExactErrorLevelFilter(FeedbackMessage.ERROR);
```