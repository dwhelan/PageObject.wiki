You may want to check if a particular page is active. You can do this with the pages's `IsActive` property.

For example, if you clicked a link on one `Page`  you want to check if the browser is now on another `Page`:

```cs
var homePage = new HomePage(session);
var aboutPage = new AboutPage(session);

homePage.Visit();
homePage.About.Click();

Assert.That(aboutPage.IsActive);
```

## Matching schemes
You may have multiple schemes that you want to treat equivalently. For example, Google redirects `http` requests to the same url but with an `https` scheme. To handle this you can use the `SchemeMatches` parameter for the `Page`. This is a an array of schemes that you want to consider as being valid for the page.

```cs
[PageAt("http://www.google.com", SchemeMatch = new[]{"https"}]
public class HomePage : Page
{   
    ...
}  
```
`IsActive` will return `true` if the browser is on `http://www.google.com/` or `https://www.google.com/`.

## Matching hosts
You may have multiple hosts that you want to treat equivalently. For example, Google redirects requests from `google.com` to `www.google.com`. To handle this you can use the `HostMatches` parameter for the `Page`. This is a regular expression string that is used to match the browser location:

```cs
[PageAt("https://www.google.com", HostMatch = "(www\.)?google\.com")]
public class HomePage : Page
{   
    ...
}  
```

`IsActive` will return `true` if the browser is on `https://www.google.com/` or `https://google.com/`.

## Matching ports
You may have multiple ports that you want to treat equivalently. For example, the default port for `https` is 443 and we may want to consider urls with or without the `:443` in the their urls as equivalent, like https://www.google.com:443` to `https://www.google.com`. To handle this you can use the `PortMatches` parameter for the `Page`. This is a an array of equivalent ports for the page:

```cs
[PageAt("https://www.google.com", PortMatch = new[] { 443 }?google\.com")]
public class HomePage : Page
{   
    ...
}  
```

**Note** that the `Coypu` browser will use a port of `-1` if no port is specified for the current page uri.

`IsActive` will return `true` if the browser is on `https://www.google.com/` or `https://www.google.com:443/`.

## Matching paths
You may have multiple paths that refer to the same resource. To handle this you can use the `PathMatches` parameter for the `Page`. For example, at Google the paths `about/` and `intl/en/about/` refer to the same page. `PathMatches` is a regular expression string that is used to match the browser location:

```cs
[PageAt("https://www.google.com/about/", PathMatch = "(intl/../)?about/")]
public class HomePage : Page
{   
    ...
}  
```

`IsActive` will return `true` if the browser is on `https://www.google.com/about/` or `https://www.google.com/intl/en/about/`.

## Inheriting match attributes
If the page does not have a `scheme`, `port` or `host` match attribute then its base page will be checked for those attributes.

```cs
[PageAt("http://www.google.com", SchemeMatch = new[]{"https"}. HostMatch=".*\.google\.*", PortMatch = new[] { 80, 443 }]
public abstract class GooglePage : Page
{   
    ...
}    

[PageAt(typeof(GooglePage), "/"]
public class HomePage : Page
{   
    ...
} 

[PageAt(typeof(GooglePage), "/about"]
public class AboutPage : Page
{   
    ...
}  

[PageAt(typeof(AboutPage), "/careers"]
public class CareersPage : Page
{   
    ...
}  
```

The `scheme`, `host` and `port` match attributes from the `GooglePage` will be used when checking whether the `HomePage`, `AboutPage` or the `CareersPage` is active since the latter pages all eventually have `GooglePage` as a base page.

**Note**: the `path` match attribute is not obtained from a base page because each page should have its own path.
