
First, make sure you can build the library by following the installation guide [here](https://github.com/FullSpectrumWebForms/FullSpectrumWebForms)  

Then, head to the "ProjectTemplate" folder inside the FSW repository you just cloned.  
If you want, you can copy that folder somewhere else on your PC, it doesn't have to stay in the FSW project folder.
Navigate to `/ProjectTemplate/ProjectTemplate/References/` folder, there should be a powershell file ( file with the `ps1` extension ). Execute it, this will build FSW from the git repository and cleanup after. If you see errors while the script is running but still get 3 ".dll" after, just ignore the errors.
Once this is done, you can either open the "ProjectTemplate" in VSCode or open the "ProjectTemplate.sln" in Visual Studio.  
Everything should be configured correctly!

If you run the project, you will see an empty page with a button, if everything went right, clicking the button should change the text!