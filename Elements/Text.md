A `Text` object is used to interact with a `input text` with any value `type` such as `text`, `password`, `email` and so on. A `datalist` attribute is also supported.

```html
<input name='name' type='text'>
```

A `textarea` element is also supported:

```html
<textarea name='name'></textarea>
```

### Declaring a text element
```cs
using static OpenQA.Selenium.Keys;

[PageAt("http://example.com")]
public class TestPage : Page 
{
    [Element("name")]
    public Text UserName => Element<Text>();
}
```

### Setting text
```cs
UserName.Value = "Ada Lovelace";
```

### Geting text

```cs
UserName.Value; // "Ada Lovelace"
```

### Keyboard interactions
You can use `SendKeys` to update text by emulating keystrokes:

```cs
UserName.SendKeys("abc");         // enter "abc" into the text element
UserName.SendKeys(Control + "a"); // select all text 
UserName.SendKeys(Home);          // position cursor at start of text element
UserName.SendKeys(End);           // position cursor at end of text element
```