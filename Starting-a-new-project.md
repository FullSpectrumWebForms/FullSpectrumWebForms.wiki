# Creating a project from scratch

## On Windows

### Using Visual Studio

First, make sure you can execute the test project. Please, follow the steps provided [here](https://github.com/FullSpectrumWebForms/FullSpectrumWebForms).

After building the test project, create a new project in Visual Studio.
**File->New Project->Web->ASP.NET Web Application**

This will open a form where you can choose between different templates. I recommend "Empty" since we're not going to use pretty much anything of asp.net core.
You can also select if you want to run .net core or .net framework, at the top left corner of the form. If you want your program to be compatible with Linux, use the .net core. If you are unsure, take a look [here](https://msdn.microsoft.com/en-us/magazine/mt842506.aspx) to learn the differences. If you have the choice, I recommend using .net core.
When you're ready, hit "OK".

In the **Solution Explorer** right click "Dependencies" and "Add References" then "Browse" and browse to the .dlls generated when we built the test project previously.
Note that there are 3 .dll required ( note that the folders will varie a little if you are using .net framework ) :
1. FullSpectrumWebForms.dll, this is the main library, located in "src/FullSpectrumWebForms/bin/Debug/netstandard2.0"
2. FSW.Semantic.dll, this will provide additional controls using [Semantic-ui](https://semantic-ui.com/). It can be located in "src\FullSpectrumWebForms_Semantic\bin\Debug\netstandard2.0".
3. FullSpectrumWebForms_ASPC.dll, this tells FSW how to interact with asp.net core.

We must now connect asp.net core to FSW!
Visual Studio created a "Startup.cs" file in the root of the new project, open it and replace the "Startup" class with this:
>
    public class Startup
    {
        public Startup(IConfiguration configuration)
        {
            Configuration = configuration;
        }

        public IConfiguration Configuration { get; }

        // This method gets called by the runtime. Use this method to add services to the container.
        public void ConfigureServices(IServiceCollection services)
        {
            FSW_ASPC.Startup.ConfigureServices(services);
            FSW.Semantic.Startup.ConfigureServices(services);


            var mvc = services.AddMvc();
            FSW_ASPC.Startup.ConfigureMvc(mvc);
            FSW.Semantic.Startup.ConfigureMvc(mvc);
            
        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app, IHostingEnvironment env)
        {
            FSW_ASPC.Startup.Configure(app, env);
            FSW.Semantic.Startup.Configure(app, env);

            if (env.IsDevelopment())
            {
                app.UseBrowserLink();
                app.UseDeveloperExceptionPage();
            }
            else
            {
                app.UseExceptionHandler("/Error");
            }

            app.UseStaticFiles();

            app.UseMvc();
        }
    }``

If you don't want to use semantic simply remove the lines referencing it.
You may need to add this at the top of the file : `using Microsoft.Extensions.Configuration`
If Visual Studio complains about the "UseBrowserLink" line, add this NuGet package to the project : 
[Microsoft.VisualStudio.Web.BrowserLink](https://www.nuget.org/packages/Microsoft.VisualStudio.Web.BrowserLink/)

Now that FSW is linked to your project, we can start creating web pages!
Create a "Pages" folder in Visual Studio and create a file named "_layout.cshtml" in it.
This would've already be done if we started from a template project.
Put this in it:
>
    <!DOCTYPE html>
    <input id="pageId" style="display:none" value="@Model.CurrentPageID" />
    <input id="pageIdAuth" style="display:none" value="@Model.CurrentPageAuth" />
    <input id="typePath" style="display:none" value="@Model.CurrentPageTypePath" />
    <html>
    <head>
        <meta charset="utf-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    
        <link rel="stylesheet" href="/fsw.semantic.min.css" />
        <link rel="stylesheet" href="/fsw.min.css" />
    
        <script src="\fsw.min.js"></script>
        <script src="\fsw.semantic.min.js"></script>
    
    </head>
    <body>
        @RenderBody()
    
        @RenderSection("Scripts", required: false)
    </body>
    </html>
``

This is the basic html file that is loaded when you load any page. The custom content of your page will be put in the `@RenderBody()` section.

Now we need to create the index page. Add a new "Razor Page" in the "Pages" folder. You will be prompted with a small form, enter "Index". You can either specify the layout we just created or create a `_viewstart` file to specify the default layout. For now, lets just specify the layout there.
If you open the html content ( simply double-click on the file we just created ), replace the line `@model FromScratch.Pages.IndexModel` with `@model FSW_ASPC.ModelBase<ProjectName.Pages.IndexPage>`
Just replace 'ProjectName' with the name of your project.
For now, it will complain that `IndexPage` does not exist. Let's load the .cs file. To do so, right click the file we just created and "Go to PageModel".
Replace the "IndexModel" class with this one : 

>
    public class IndexPage : FSW.Core.FSWPage
    {
        public override void OnPageLoad()
        {
            base.OnPageLoad();
        }
    }
``

And we're done!
You should be able to run the project. Because there is just a `<h2>` in the html file, all you'll see is "Index" appear in your browser. If you want to be sure everything works, you can add some FSW controls to your page.

#### !!Some tests!!
Try adding a `<button>` element to your html code :  
`<button id="BT_Test" data-po-Text="Hey!"></button>`

Declare a button in the cs code ( in the `IndexPage` class directly, as a public or a private field ) :  
`FSW.Controls.Html.Button BT_Test = new FSW.Controls.Html.Button();`

You can now bind events to the button : 
In the `OnPageLoad` method, listen to the `OnButtonClicked` event of the button.
Type `BT_Test.OnButtonClicked +=`, Visual Studio should propose to create a new method automaticly, just hit tab to do it.
Replace the content of the newly created `BT_Test_OnButtonClicked` method with something more usefull, like: `BT_Test.Text = "Wow!";`  
Your .cs class should look like this:  
> 
    public class IndexPage : FSW.Core.FSWPage
    {
        FSW.Controls.Html.Button BT_Test = new FSW.Controls.Html.Button();

        public override void OnPageLoad()
        {
            base.OnPageLoad();

            BT_Test.OnButtonClicked += BT_Test_OnButtonClicked;
        }

        private void BT_Test_OnButtonClicked(Button button)
        {
            BT_Test.Text = "Wow!";
        }
    }

Now run the project, and click on the button!  
Don't forget, this is a basic button, for more 'style' take a look at the semantic controls!
