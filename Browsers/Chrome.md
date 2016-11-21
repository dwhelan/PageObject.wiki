The easiest way to get Chrome support is to install the `Selenium.WebDriver.ChromeDriver` NuGet package in your test project: 
`Tools` | `NuGet Package Manager` | `Manage NuGet Packages for Solution`.

For VS 2013, run `Tools` | `NuGet Package Manager` | `Packages Manager Console` and enter the following:

```
PM> Install-Package Selenium.WebDriver.ChromeDriver
```

This package will download the ChromeDriver and copy it to your output folder so you do not need to download the driver, check it into your reposotory or add it to your Windows PATH.
