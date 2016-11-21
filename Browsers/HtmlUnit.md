The easiest way to use the HtmlUnit browser is to install the `Selenium.WebDriver.Server` NuGet package in your test project: 
`Tools` | `NuGet Package Manager` | `Manage NuGet Packages for Solution`.

For VS 2013, run `Tools` | `NuGet Package Manager` | `Packages Manager Console` and enter the following:

```
PM> Install-Package Selenium.WebDriver.Server
```

This package will download the standalone Server server and copy it to your output folder so you do not need to download it, check it into your repository or add it to your Windows PATH.

The standalone server is needed because the `HtmlUnit` browser requires the Selenium standalone server to be running.

Before using the `HtmlUnit` browser (with or ou will need to start the stand-alone Selenium server). You can do this with `c#` code:

```cs
seleniumServer = new Process
{
    StartInfo =
    {
        FileName = "java",
        Arguments = @"-jar selenium-server-standalone.jar",
        UseShellExecute = false
    }
};
seleniumServer.Start();
```

The following code will stop the standalone server:

```cs
seleniumServer.Kill();
```
