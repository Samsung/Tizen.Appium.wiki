Before building the Tizen project, you need to add Tizen.Appium nuget.

1. Find Tizen.Appium nuget and install it.

[Image]

2. The following screenshot shows the `UITEST` compiler variable set for Debug builds.
![image](https://user-images.githubusercontent.com/16184582/54740402-a4319500-4bfe-11e9-83ac-17a86aef25b4.png)

3. Add initialize code like followings based on the UI framework type of the application.
   - Add `TizenAppium.StartService();` under `OnCreate()` method.

### Xamarin.Forms
```c#
using Tizen.Appium;

class Program : global::Xamarin.Forms.Platform.Tizen.FormsApplication
{
    protected override void OnCreate()
    {
        base.OnCreate();
#if UITEST
        TizenAppium.StartService();
#endif
        LoadApplication(new App());
    }

    static void Main(string[] args)
    {
        var app = new Program();
        global::Xamarin.Forms.Platform.Tizen.Forms.Init(app);
        app.Run(args);
    }
}
```

### ElmSharp
 - Tizen.NET 6.0 (nuget) or above is required.
```c#
using Tizen.Appium;

class App : CoreUIApplication
    {
        protected override void OnCreate()
        {
            base.OnCreate();
#if UITEST
            TizenAppium.StartService(AppType.ElmSharp);
#endif
            Initialize();
        }

        void Initialize()
        {
			// Your UI code is here.
        }

        static void Main(string[] args)
        {
            Elementary.Initialize();
            Elementary.ThemeOverlay();
            App app = new App();
            app.Run(args);
        }
```
### NUI
 - Tizen.NET 6.0 (nuget) or above is required.
```c#
using Tizen.Appium;

class Program : NUIApplication
{
    protected override void OnCreate()
    {
        base.OnCreate();
#if UITEST
        TizenAppium.StartService(AppType.NUI);
#endif
        Initialize();
    }

    void Initialize()
    {
		// Your UI code is here.
    }

    static void Main(string[] args)
    {
        var app = new Program();
        app.Run(args);
    }
}
```