Appium uses `AutomationId` to find information of each element of an app.
Therefore, the `AutomationId` must be set in the elements of the Test Application.
I created the xamarin sample app(AppiumTest) which sets the `AutomationId` on each element.<br>
You should set the `AutomationId` like below code.
> The value of each `AutomationId` should be different.

##Xamarin.Forms
```xml
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:AppiumTest"
             x:Class="AppiumTest.MainPage"
             Title="Main">
    <StackLayout HorizontalOptions="FillAndExpand"
                 VerticalOptions="FillAndExpand">
        <Entry HorizontalOptions="FillAndExpand"
               FontSize="Large"
               BackgroundColor="Yellow"
               AutomationId="Entry" />
        <Slider HorizontalOptions="FillAndExpand"
                Minimum="0"
                Maximum="100"
                AutomationId="Slider" />
        <Label Text="Hello Tizen"
               VerticalOptions="Center"
               HorizontalOptions="Center"
               FontSize="Large"
               VerticalTextAlignment="Center"
               AutomationId="Label"
               x:Name="label" />
        <Button Text="Button Test"
                HorizontalOptions="FillAndExpand"
                AutomationId="Button"
                Clicked="Button_Clicked" />
    </StackLayout>
</ContentPage>
```

##ElmSharp
```c#
```

##NUI
Window.Instance.KeyEvent += OnKeyEvent;

TableView contentContainer = new TableView(3, 1);

TextLabel text = new TextLabel("Hello Tizen NUI World");
text.HorizontalAlignment = HorizontalAlignment.Center;
text.VerticalAlignment = VerticalAlignment.Center;
text.TextColor = Color.White;
text.PointSize = 12.0f;
text.HeightResizePolicy = ResizePolicyType.FillToParent;
text.WidthResizePolicy = ResizePolicyType.FillToParent;
text.AutomationId = "text";

TextLabel test = new TextLabel("test");
test.HorizontalAlignment = HorizontalAlignment.Center;
test.VerticalAlignment = VerticalAlignment.Center;
test.TextColor = Color.White;
test.PointSize = 10.0f;
test.HeightResizePolicy = ResizePolicyType.FillToParent;
test.WidthResizePolicy = ResizePolicyType.FillToParent;
test.AutomationId = "test";

PushButton button = new PushButton();
button.LabelText = "Button";
button.HeightResizePolicy = ResizePolicyType.FillToParent;
button.WidthResizePolicy = ResizePolicyType.FillToParent;
button.AutomationId = "button";

button.Clicked += (s, e) =>
{
    test.Text = "button clicked";
    return true;
};

contentContainer.AddChild(text, new TableView.CellPosition(0));
contentContainer.AddChild(test, new TableView.CellPosition(1));
contentContainer.AddChild(button, new TableView.CellPosition(2));

Window.Instance.Add(contentContainer);
```c#

```