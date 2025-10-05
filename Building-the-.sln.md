## Building SysBot.Pokemon

### Before Building
* Ensure you have [.NET 9.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/9.0) installed.
* This need to be the Build App; Runtime is not sufficient.

### Building Instructions
1. Install an IDE. This example uses [Visual Studio 2022](https://visualstudio.microsoft.com/downloads/).

1. Select `Git > Clone Repository` and provide the URL `https://github.com/Manu098vm/ManuBot.NET`.  
    ![image](https://user-images.githubusercontent.com/30205550/225780794-1c973c99-c27d-4279-b7d8-ef4ebacba3d9.png)  
    If you already had a folder at the Path, you can delete it to clone a fresh copy or select a new folder.  
    ![image](https://user-images.githubusercontent.com/30205550/225830596-7008a442-3b78-4a24-8e24-49590ebabab3.png)  
	
1. OPTIONAL: If you have specific `PKHeX.Core` or `PKHeX.Core.AutoMod` DLL files you want to use during the build process, place them in the `SysBot.Pokemon/deps` folder, replacing the existing ones.

1. In the top menu bar, select "SysBot.Pokemon.WinForms" as the Startup project. You can choose either "Debug" or "Release".  
    ![image](https://github.com/kwsch/SysBot.NET/assets/30205550/a6080615-6652-429e-980a-736033a75bfd)

1. If there have been new changes since you cloned the repository, you can get them by selecting `Git > Pull`. This assumes you haven't made any changes.  
    ![image](https://user-images.githubusercontent.com/30205550/226114974-f8c44636-c957-414a-a12f-3da528d1c828.png)

1. Open the solution under Solution Explorer. Right-click on the solution and select "Rebuild Solution", or use `Build > Rebuild Solution` from the top menu.  
    ![image](https://user-images.githubusercontent.com/30205550/225781029-6bc76ed3-ea89-48b4-8f08-4b66ae8cbeb6.png)  ![image](https://user-images.githubusercontent.com/30205550/225823398-da3f8ca8-6308-48f7-a207-1840748f9827.png)  

1. The program will build to the location in the "Output" window at the bottom. Navigate to this Winforms folder to find `SysBot.exe`.  
    ![image](https://github.com/user-attachments/assets/1ad1a86d-60e3-4b7b-9fe5-3b168be2affe)

### Building as a Single File  
Optionally, you can build locally as a single file. This will not allow you to add extra DLLs in the same folder, so ensure you have added PKHeX Core to the NuGet folder and any dependencies in the solution prior to publishing.  
1. Right click on "SysBot.Pokemon.Winforms" in the Solution Explorer and select "Publish."  
    ![image](https://user-images.githubusercontent.com/30205550/226063171-04b0d7c2-c5e6-4161-ab86-616cfb62d4ad.png)  

2. Click on "Show All Settings" and ensure that your configuration uses an x64 profile (Release or Debug are both fine). Select a target location, and check "Produce Single File". Your settings should look like this.  
    ![image](https://github.com/user-attachments/assets/bd55a0d6-36c5-4bc9-a35c-d570c23b49ec)

3. Save your settings and click "Publish". This should build to the folder you selected.