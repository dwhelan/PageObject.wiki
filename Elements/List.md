A `List` object is used to interact with a `select` element.

```html
<select name='options'>
  <option id='1' value='one'>first</option>
  <option id='2' value='two'>second</option>
</select>
```

### Declaring a list
```cs
using static OpenQA.Selenium.Keys;

[PageAt("http://example.com")]
public class TestPage : Page 
{
    [Element("name")]
    public List Options => Element<List>();
}
```

### Select an option
When selecting an option you can select by the option `text` (preferred - as this is what the user sees) or the option `value` attribute.

Each of the following statements will select the "first" option:
```cs
Options.Value = "first";
Options.Select("first");
Options.Click("first");

Options.Value = "one";
Options.Select("one");
Options.Click("one");
```

### Get selected option

```cs
Options.Value; // "first"
```

### Get all options

```cs
Options.Options; // "first", "second"
```

### Keyboard interactions
You can use `SendKeys` to control the selected option by emulating keystrokes:

```cs
Options.SendKeys(Home); // select the first option 
Options.SendKeys(End);  // select the last option 
Options.SendKeys(Up);   // select the previous option 
Options.SendKeys(Down); // select the next option 
Options.SendKeys("f");  // will select the first option starting with "f" 
```
