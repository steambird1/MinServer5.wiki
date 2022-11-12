Postback is a new function which is supported since BluePage 2.0.
It supports:
```
<?blue initial

# Function like this will be called if they're listened below.
function [HTML Control]_[HTML Event]:
    # Your code ...
    # Here, you can use 'postback.get' and 'postback.set'.
?>
<?blue postback
listen [HTML Control].[HTML Event]
postback [HTML Control].[HTML Attribute]
...
?>
```
**Postback cannot be used as index file, or the postback will fail.**
