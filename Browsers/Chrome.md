The easiest way to get Chrome support is to install the `Selenium.WebDriver.ChromeDriver` NuGet package in your test project.

At the package manager console in Visual Studio enter the following:

```
PM> Install-Package Selenium.WebDriver.ChromeDriver
```

This package will download the ChromeDriver and copy it to your output folder so you do not need to download the driver, check it into your repository or add it to your Windows PATH.
