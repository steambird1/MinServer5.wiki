The receiver content is a `list` of `post_data`.
Each `post_data` object contains:
* `.name` (Variable) -- The name of the field.
* `.open` (Function) -- Returns `binary_reader` object, the content.
* `.attributes` (Variable) -- An object, the attributes of the field.

To use the `post_data`, use `<form>` like:
```html
<form action="/example.bp" method="POST" enctype="multipart/form-data">
    <!--
    It is important to use 'enctype="multipart/form-data"', or `post_data` can't be
    resolved correctly.
    -->
    <input type="text" name="example" />
    <input type="submit" />
</form>
```
And as for server `example.bp`:
```
<?blue initial
sender.write_header "HTTP/1.1",200,"OK"
sender.write_attribute "Content-Type","text/html"
?>
<?blue autolen
?>
<?blue
# BlueBetter code must be tab!
for i=0~receiver.content.length:
    # Since BlueBetter version 1.10a The 'object' cannot include any calculation.
    # But function call is acceptable.
    set cur=receiver.content:i
    set obj=object cur
    if obj.name="example":
        set f=object obj.open
        echo (trim f.read_to_end)
        f.close
        break
?>
```

Please notice that if the `enctype` is not `multipart/form-data` (e.g. Using `XMLHttpRequest` and the content is filled in `send()`), the `receiver.content` will be a `post_data` object without any attribute or name.
You can use these code to judge whether it is posted from a form:
```
<?blue initial
sender.write_header "HTTP/1.1",200,"OK"
sender.write_attribute "Content-Type","text/html"
?>
<?blue autolen
?>
<?blue
set s=new list
if inheritanceof receiver.content,s:
	echo "From correct &lt;form&gt; call"
else:
	echo "Not from correct &lt;form&gt; call (e.g. XMLHttpRequest)"

```