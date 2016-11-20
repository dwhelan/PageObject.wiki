# Phantomjs
The easiest way to get PhantomJS support is to install the `Selenium.WebDriver.PhantomJS` NuGet package in your test project: 
`Tools` | `NuGet Package Manager` | `Manage NuGet Packages for Solution`.

For VS 2013, run `Tools` | `NuGet Package Manager` | `Packages Manager Console` and enter the following:

```
PM> Install-Package Selenium.WebDriver.PhantomJS
```

This package will download the PhantomJS driver and copy it to your output folder so you do not need to download the driver, check it into your repostory or add it to your Windows PATH.
