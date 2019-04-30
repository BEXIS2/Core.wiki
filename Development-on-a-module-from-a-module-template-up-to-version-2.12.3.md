### Issue

In the current version of BEXIS2 there is a problem if you want to work on a new module and use the module template for it.

>The problem is that the view search engine of the MVC framework does not find the views anymore because the structure of the projects has changed. To solve this you have to do the following.

### Solution

1. Copy the class "CustomViewEngine" from the appendix into the BEXIS2CODE\Console\BExIS.Web.Shell\Helpers directory & paste the class of the solution.

[![N|Solid](https://github.com/BEXIS2/Documents/blob/master/Images/Wiki/v2.12.3/Obstacles%20for%20Developers/Development%20on%20a%20module%20from%20a%20module%20template%20up%20to%20version%202.12.3/Custom%20View%20enginge.png)](https://github.com/BEXIS2/Documents/blob/master/Images/Wiki/v2.12.3/Obstacles%20for%20Developers/Development%20on%20a%20module%20from%20a%20module%20template%20up%20to%20version%202.12.3/Custom%20View%20enginge.png)

2. Open the Global.asax file and add the following lines to the Appliaction_Start().

```C#
protected void Application_Start()
{
 var tmp = new CustomViewEngine();
 
            foreach (var engine in ViewEngines.Engines)
            {
                if (engine is RazorViewEngine)
                {
                    ((RazorViewEngine)engine).AreaMasterLocationFormats = tmp.AreaMasterLocationFormats;
                    ((RazorViewEngine)engine).AreaPartialViewLocationFormats = tmp.AreaPartialViewLocationFormats;
                    ((RazorViewEngine)engine).AreaViewLocationFormats = tmp.AreaViewLocationFormats;
                }
            }
 
 
            app = BExIS.App.Bootstrap.Application.GetInstance(RunStage.Production);
            app.Start(WebApiConfig.Register, true);
 
            BundleConfig.RegisterBundles(BundleTable.Bundles);
}
```

3. Start program 

4. Now you should do the action and get a view back.

![https://github.com/BEXIS2/Documents/blob/master/Images/Wiki/v2.12.3/Obstacles%20for%20Developers/Development%20on%20a%20module%20from%20a%20module%20template%20up%20to%20version%202.12.3/call%20url.png](https://github.com/BEXIS2/Documents/blob/master/Images/Wiki/v2.12.3/Obstacles%20for%20Developers/Development%20on%20a%20module%20from%20a%20module%20template%20up%20to%20version%202.12.3/call%20url.png)
