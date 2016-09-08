You typically declare page objects by subclassing from the `Page` class using the `PageAt` attribute to describe it. You can provide the full path to the page, or provide a base page with a relative path from the base. The base page can specified either as Url or as another `Page`.

The class **must** have a public constructor that accepts a single parameter as the `PageSession` object which you should then pass to the base constructor. 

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

If you prefer, you can provide the path to the base `Page` constructor instead:

```cs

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


