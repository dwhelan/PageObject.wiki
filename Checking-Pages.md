You may want to check if a particular page is active. You can do this with the `IsActive` property.

For example, if you clicked a link on one `Page`  you want to check if the browser is now on another `Page`. For example:

```cs
var home = new HomePage(session);
var about = new AboutPage(session);

home.Visit();
home.About.Click();

Assert.That(about.IsActive);
```

## Handling host aliases
You may have multiple hosts that you want to treat equivalently when checking whether the page is active. For example, Google redirects requests from `google.com` to `www.google.com`. To handle this you can use the `HostMatches` parameter for the `Page`. This is a regular expression string that is used to match the browser location:

```cs
[PageAt("https://www.google.com", HostMatch("(www\.)?google\.com"))]
public class HomePage : Page
...
```
`IsActive` will return `true` if the browser is on `https://www.google.com/` or `https://google.com/`.

## Handling path aliases
You may have multiple paths that refer to the same resource.To handle this you can use the `PathMatches` parameter for the `Page`. For example on Google the path `about/` and `intl/en/about/` refer to the same page. This is a regular expression string that is used to match the browser location:

```cs
[PageAt("https://www.google.com/about/", PathMatch("(intl/../)?about/)?google\.com"))]
public class HomePage : Page
...
```

`IsActive` will return `true` if the browser is on `https://www.google.com/about/` or `https://google.com/intl/en/about/`.