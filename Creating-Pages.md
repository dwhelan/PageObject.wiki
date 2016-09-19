You declare page objects by subclassing from the `Page` class.

The class **must** have a public constructor that accepts a single parameter as the `PageSession` object which you should then pass to the base constructor.

## The PageAt attribute
You can use the `PageAt` attribute to describe the class. You can provide the full path to the page, or provide a base page with a relative path from the base. The base page can be pecified either as a Url string or as another `Page`.

```cs
using PageObject;

namespace PageObject.Examples
{
    [PageAt("https://www.google.com")]
    public class HomePage : Page
    {
        public HomePage(PageSession session) : base(session)
        {
        }
    }

    [PageAt("https://www.google.com/about")]
    public class AboutPage : Page
    {
        public AboutPage(PageSession session) : base(session)
        {
        }
    }

    [PageAt("https://www.google.com", "/about")]
    public class AboutPage2 : Page
    {
        public AboutPage(PageSession session) : base(session)
        {
        }
    }

    [PageAt(typeof(HomePage), "/about")]
    public class AboutPage3: Page
    {
        public AboutPage(PageSession session) : base(session)
        {
        }
    } 
}
```

## The Page Constructor
If you prefer, you can provide the base and relative path to the base `Page` constructor instead:

```cs
using PageObject;

namespace PageObject.Examples
{

    public class HomePage : Page
    {
        public HomePage(PageSession session) : base(session, "https://www.google.com")
        {
        }
    }
    
    public class AboutPage : Page
    {
        public AboutPage(PageSession session) : base(session, "https://www.google.com/about")
        {
        }
    }

    public class AboutPage2 : Page
    {
        public AboutPage2(PageSession session) : base(session, "https://www.google.com", "/about")
        {
        }
    }
       
    public class AboutPage3 : Page
    {
        public AboutPage3(PageSession session) : base(session, typeof(HomePage), "/about")
        {
        }
    }
        
    public class AboutPage4 : Page
    {
        public AboutPage2(PageSession session) : base(session, new Uri("https://www.google.com"), "/about")
        {
        }
    }
}
```

## A Combination
You can combine the above two approaches provided there is no ambiguity in the base or the relative path.
```cs
using PageObject;

namespace PageObject.Examples
{

    public class HomePage : Page
    {
        public HomePage(PageSession session) : base(session, "https://www.google.com")
        {
        }
    }
    
    [PageAt(typeof(HomePage))]
    public class AboutPage : Page
    {
        public AboutPage(PageSession session) : base(session, "/about")
        {
        }
    }

    [PageAt(typeof(HomePage), "/about")]
    public class AboutPage2 : Page
    {
        // This will raise a `PageObjectException` if you try to create the page because
        // the relative path is specified in the PageAt attribute and the constructor.
        public AboutPage2(PageSession session) : base(session, "/about")
        {
        }
    }
}
```
