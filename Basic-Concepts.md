# SignalR
FSW use SignalR for the communication between the client and server. It enables two side communication, meaning the server can send datas to the client without having to wait for the client to ask for them. To learn more about SignalR, head [here](https://docs.microsoft.com/en-us/aspnet/core/signalr/introduction?view=aspnetcore-2.1)

# FSWPage
A FSWPage is the entry point of every application. When the user connect to the server, the associated FSWPage is constructed but not initialized. The page will be initialize when the client send the "Initialize" request from SignalR, creating a "permanent" connection between the client and the server. Once this is done, FSW will go through the controls already instantiated inside the page and initialize them. The "OnPageLoad" method is the last method to be called, when everything else is ready. Note that this is almost the only time where a control may be created without being initialized right away.

# Controls
### ControlBase
A ControlBase, as the name suggest, is the base of all controls. It is an abstract class, meaning no instance of "ControlBase" alone can exist. It does not represent by itself a UI element. It contains the basic information used by FSW to handle the control: 
1. A unique Id generated automatically
2. An optional "Parent" control. The only moment this is not set is when the control is declared directly in the FSWPage class and is initialized before the OnPageLoad by FSW itself. In every other case, a control is owned by another control!
3. A collection of "Children". This is mostly useful for html elements, but it can also be used to "package" multiple controls together, so that removing the parent will also remove the children.
4. A list of [Control Properties](https://github.com/FullSpectrumWebForms/FullSpectrumWebForms/wiki/Basic-Concepts#control-properties), although the ControlBase class does not offer any property by its own.   
   
To remove a control, simply remove it from the parent:
> parentControl.Children.Remove(childControl);  

Or call `Remove();` on the control. Please note that you cannot use the control anymore after that! It cannot be added to another parent. You can check if a control is still "alive"/"active" by using the `IsRemoved` property.

### HtmlControlBase
HtmlControlBase is the parent of all "UI" controls. It is not an abstract class, meaning you can create a HtmlControlBase to map to any basic UI element that does not requires advanced features ( Ex, `<p>`, `<br>`, ... ). The HtmlControlBase offers all the basic properties to manipulate a control: 
1. Adding or removing css classes, in html: `class="..."`
2. Adding or removing attributes, in html: `theAttribute="..."`
3. Adding or removing css properties, in html: `style="cssProperty: value;"`  

It also offers some usefull C# properties to manipulate them more easily:
1. Width, Height
2. Color, BackgroundColor
3. Display ( `display: block`, `display: flex`, ... )
3. Float ( `float: left`, `float: right`, ... )
4. PaddingLeft, right
5. ...   

The HtmlControlBase offer a "InnerText" property for basic element, like `<p>` or `<a>`. It changes the text inside the control ( `<p>inner text here</p>` )  
A "OnClicked" event is also provided, although it is disabled by default until you bind a method to it ( for performance reasons )  
A lot more is included in a HtmlControlBase, for more information please refer to the [API Reference](https://github.com/FullSpectrumWebForms/FullSpectrumWebForms/wiki/API-Reference) section of the wiki.  

### Control Properties
A control property is a value that is shared between the client and the server. It is associated with a control and is used by the control both client and server side. If a control need to store a value that the client doesn't need to access than it must not be stored in a control property. Note that a control property isn't a C# property, you still can use C# properties. A basic example of a control property is the "Text" property of a "TextBox" : 
>
    public string Text
    {
        get => GetProperty<string>(PropertyName());
        set => SetProperty(PropertyName(), value);
    }

Every time the `Text` property is set, an event is sent to the client to inform him of the change. The client code in the TextBox control will then update the text inside the <input> element. Of course the property is also declared client-side: 
>
    (typescript)
    get Text(): string {
        return this.getPropertyValue<this, string>("Text");
    }
    set Text(value: string) {
        this.setPropertyValue<this>("Text", value);
    }

Both the client and the server can listen to "on changed" events for any number of properties at the same time.
Most of the time, controls will listen to FSW events internally and offer you "cleaner" events. Like the OnTextChanged event of the TextBox : 
> TB_Test.OnTextChanged += TB_Test_OnTextChanged;

### Custom Control Event
A custom control event is a event exchanged between the client and the server, they go both ways. They are used internally inside controls. By example, it is used to indicate that a user pressed the 'Enter' key in a TextBox: 
> that.customControlEvent("OnEnterPressedFromClient", {});    

It is also useful to send information that you don't necessarily want or need to store in properties, or if you have a very big set of data and want to update it partly instead of sending all the data again.

# Session
In FSW, a session is just like any other session you know. It is used to store information about a client and keep it even when the client navigate the different pages or leave for a short amount of time. It is automatically created when the user first connect, an id and an authentication is stored using cookies in the client browser and used to match the client to an existing session. In case of an invalid authentication or invalid id, a new session is generated. As long as there is a connection to a page, the session will stay active. If the client closes all the pages, the sessions will stay active for an additional 8 hours. ( will soon be configurable )  
The life span of the session is reinitialized if the user connect again before the session is disposed.  
To access the session, use the `Session` property on a page. If you are creating your own controls and need to access the session from inside a control, you can use the `Session` property obtained via the `ControlBase` class.  
To set or get values to the session you can either use the `GetObject<T>(string key)` method, or the index operator ( `Session["MyKey"]` ). `GetObject` will throw an exception if the key is not found, the index operator will return null.    
The easiest way to handle sessions is to create a class and have a single instance of this class for each session. You can than add a property to your page and access it without having to "hardcode" strings everywhere : 
>
    public MySessionClass MySession
    {
        get => base.Session.GetObject<MySessionClass>("MySession");
        set => base.Session["MySession"] = value;
    }

# Hosted Services

In FSW, a hosted services is a thread running in background on the server. It is used to execute code without blocking the communications between client and server.  
It is very important to remember that you **cannot** access any FSW controls from a hosted service ( from a thread ) without locking the page. FSW **can and will** use the control inside a page while the hosted service is running. This could cause concurrent access to the same variable. There are a lots of tutorials out there where you can learn about multi-threading, before using hosted services you should take a look if you are unsure about this!  
You can prevent a FSWPage from accessing its controls by using the `ServerSideLock` property of the FSWPage like so : 
>
    using(ServerSideLock)
    {
        MyControl.MyProperty = theValue;
    }

The changes made to controls inside a `ServerSideLock` are processed once you dispose of the lock ( when you exit the `using` ). You only have to use the ServerSideLock when inside a Hosted Service, all events called by controls are already inside a ServerSideLock. By example, if you listen to "OnButtonClicked", you don't need to use a ServerSideLock inside the callback!

### Hosted services per page instances

To register a new hosted service you can use one of the 2 following methods on a FSWPage :  
> RegisterHostedService(Action callback, HostedServicePriority priority = HostedServicePriority.Medium) 

Use this method when you have something you want to execute once. If you are starting a lot of small services, specify a priority, they will be executed in their priority order, one by one. If you need a hosted service to run continually or want to execute something right away and skip priorities, set the priority to `HostedServicePriority.NewThread`.  
Note that these hosted services won't quit themselves if the client close the page! They will quit only when you exit them! You can use a `ManualResetEvent` provided by the FSWPage to check if the page was closed : `BackgroundServiceReset` 

> public void RegisterHostedService(TimeSpan callbackInterval, Action callback)  

Use this method when you need to call some code every once in a while. By example if you need to update a value from the DB every 15 seconds, set the `callbackInterval` to `TimeSpan.FromSeconds(15)`, and the callback will be executed every 15 seconds in a background thread.  
If you registered a hosted service with a TimeSpan, the service will free itself if the page is closed by the user, but only once the callback is completed.

### Static Hosted Service
A Static Hosted Service is a special kind of Hosted Service. There can only be a single Static Hosted Service per type of page ( **!!not per instance!!**).
A Static Hosted Services is useful if you need to execute some code in background, regardless of how many clients are connected. By example, if you need to update some values in the DB every 15 seconds but the values are the same for every client, you can use a static hosted services to requests the value every 15 seconds and "push" the new value to every clients, instead of creating a "normal" hosted service on each client and requesting the value for each of them.
The Static Hosted Service offers special access to a list of all active FSWPage. You can use it call methods on every or some pages. You can also listen to the `OnNewConnection` and `OnConnectionClosed` events to be informed every time a client connect or disconnect.  
To create a Static Hosted Service, create a new class based on `FSW.Core.StaticHostedService`. You will need to specify the class of your FSW page as a template:   
`public class MyStaticHostedServiceForMyPage: FSW.Core.StaticHostedService<MyPage>`

You will need to create a single instance of this class ( a singleton ) : 
> public static readonly MyStaticHostedServiceForMyPage StaticHostedServicePageSingleton = new MyStaticHostedServiceForMyPage();

Note that by using this simplistic method for the singleton, the Static Hosted Service will only start when at least one user loaded the FSWPage. 

# Template Container
A Template Container is a special control allowing you use the content of an HTML file as a template for you controls or pages. It allows you to use complex HTML layouts without generating it all using FSW. To create a template, you need to create an HTML file in either the wwwroot or the "Pages" folder of your project. The path to the file is provided to the TemplateContainer control at creation. You can then use a [Custom Control Selector](https://github.com/FullSpectrumWebForms/FullSpectrumWebForms/wiki/Basic-Concepts#custom-control-selector) to map control to the html elements inside your template, or use the provided method of the TemplateContainer class to let it do the work for you.  
Once you've created a TemplateContainer, the html file will be downloaded client-side ( using a standard GET HTTP request ) and added inside the TemplateContainer element. The html file will also be cached client-side until the client disconnect, making the TemplateContainer really fast at requesting the same template multiple times. This also allows it to be used in more stressful or aggressive way, like using a TemplateContainer for every item of a "ListView".  

# Custom Control Selector
A Custom Control Selector is an attribute you can set on any html control with a parent at its creation. It is used to specify the "selector" used on the parent to find the child. It is mainly used by the Template Container to map controls to html content after the initialization of the FSWPage but I've since opened the access to the property to resolve some more complex situation. Using the `CustomSelector` property of a control, you could use libraries that generates html code and manipulate this code even if FSW didn't generated it itself. The `CustomSelector` property uses the [find](https://api.jquery.com/find/) method of JQuery to find the match, so any selector valid with JQuery will work.  
Note that it is not possible to map multiple controls to the same UI element. It is also not possible to use a selector that would yield multiple result, as of right now this would simply select the first result. The selector also need to yield at least 1 result, or an exception will be thrown.