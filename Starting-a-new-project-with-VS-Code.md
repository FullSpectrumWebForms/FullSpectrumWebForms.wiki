First, make sure you can execute the test project. Please, follow the steps provided [here](https://github.com/FullSpectrumWebForms/FullSpectrumWebForms).

After building the test project, create a new project in VsCode terminal, in your new project folder  
type this:  
  
``shell
dotnet new web
``  
  
Now with the project created, Create a folder "Reference" in your project and copy the three dll file from FWS:
  
FSW.Semantic.dll  
FullSpectrumWebForms.dll  
FullSpectrumWebForms_ASPC.dll  
  
After, open YourProject.csproj and add this for referencing library:  
>
     <ItemGroup>
         <Reference Include="FSW.Semantic">
           <HintPath>\Reference\FSW.Semantic.dll</HintPath>
         </Reference>
         <Reference Include="FullSpectrumWebForms">
           <HintPath>\Reference\FullSpectrumWebForms.dll</HintPath>
         </Reference>
         <Reference Include="FullSpectrumWebForms_ASPC">
           <HintPath>\Reference\FullSpectrumWebForms_ASPC.dll</HintPath>
         </Reference>
       </ItemGroup>
  
  
You must also add three NuGet package in de .csproj:
>
     <PackageReference Include="Microsoft.VisualStudio.Web.BrowserLink" />
     <PackageReference Include="Microsoft.AspNetCore.SignalR.Core" Version="1.0.2" />
     <PackageReference Include="Microsoft.AspNetCore.SignalR" Version="1.0.2" />

  
We must now connect asp.net core to FSW!
VsCode open Startup.cs and replace the "Startup" class with this:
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
    }

If you don't want to use semantic simply remove the lines referencing it.
You may need to add this at the top of the file : `using Microsoft.Extensions.Configuration`

Now that FSW is linked to your project, we can start creating web pages!
Create a "Pages" folder in VsCode and create a file named "_layout.cshtml" in it (Right click and select new file).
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


This is the basic html file that is loaded when you load any page. The custom content of your page will be put in the `@RenderBody()` section.

Now we need to create the index page. Add a new "Razor Page" in the "Pages" folder. In the VsCode terminal type:
  
``shell
dotnet new page -n index
``
  
First open the html content ( simply double-click on the file we just created ), replace the line `@model FromScratch.Pages.IndexModel` with `@model FSW_ASPC.ModelBase<ProjectName.Pages.IndexPage>`
Just replace 'ProjectName' with the name of your project.
Secondly, in the index.cshtml add this line to specify the layout taken for the index page:  
>
     @{
         Layout = "~/Pages/_layout.cshtml";
     }
  
For now, it will complain that `IndexPage` does not exist. Let's load the .cs file. To do so, click the on the file index.cshtml.cs and make sure the name space is : `namespace "ProjectName".Pages` and after
Replace the "IndexModel" class with this one : 

>
    public class IndexPage : FSW.Core.FSWPage
    {
        public override void OnPageLoad()
        {
            base.OnPageLoad();
        }
    }


And we're done!
You should be able to run the project. Because there is just a `<h2>` in the html file, all you'll see is "Index" appear in your browser. If you want to be sure everything works, you can add some FSW controls to your page.

#### !!Some tests!!
Try adding a `<button>` element to your html code :  
`<button id="BT_Test" data-po-Text="Hey!"></button>`

Declare a button in the cs code ( in the `IndexPage` class directly, as a public or a private field ) :  
`FSW.Controls.Html.Button BT_Test = new FSW.Controls.Html.Button();`

You can now bind events to the button : 
In the `OnPageLoad` method, listen to the `OnButtonClicked` event of the button. First add reference `using FSW.Controls.Html;` and
Type `BT_Test.OnButtonClicked += BT_Test_OnButtonClicked;` and create a new function `private void BT_Test_OnButtonClicked(Button button)`.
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
