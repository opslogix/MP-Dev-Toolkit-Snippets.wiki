# MP Authoring Snippets Guides
## New Management Pack
>**Before you begin:** Before creating a new management pack you need to decide what type of management pack you are creating. You also need to come up with a management pack ID (MPID) and a dispay name.
>  
>For more information, consult the *Management Pack Content* document, sections *Management pack types* and *Management pack naming*.  
>
>[Management pack types](managementpacktypes.html "")  
>[Management pack naming](managementpacknaming.html "")  

<br />
To create a new management pack, start by launching Visual Studio.
<br />

![](https://user-images.githubusercontent.com/18646392/57519416-783bb180-731b-11e9-8282-235d9b3158f4.png)





Select `File` and then `New\Project`. 

<br />

![MP SelectTemplate](https://user-images.githubusercontent.com/18646392/57522519-1a12cc80-7323-11e9-8328-a36fd2c211b5.png) "Select the correct version of Operations Manager")  
Then click `Templates` and `Management Pack\Operations Manager`. Select the correct version of Operations Manager and then enter a name for the project. This should be the MPID you decided on earlier. The solution name is updated automatically. Verify that the location is correct and that the check box â€œCreate directory for solutionâ€ is checked. Click `Ok`. The project is created.  

<br />
![Click link](images/MP.MPDisplayNameLink.png "Click link to create fragment for display name and description")  
Right click the project name in the solution explorer and select `Properties`.
On the "Management Pack" tab, click `Find or Create the Management Pack Display Name and Description` link.  
A new MP Fragment opens with a display string. Update the Name tag with the management pack display name you decided on earlier. Update the Description with a short description of the management pack. Below are some  examples of descriptions:  

	This Management Pack will discover Microsoft SQL Server 2012.
	Management pack to collect alerts for Advisor Analytics
	This management pack monitors Windows Server 2012.
	Microsoft System Center Advisor Group Discovery

<br />
Right click the project name in the solution explorer and click `Add\New Folder`. Name the new folder "Scripts".

<br />
![Add new item](images/AddNewItem.png "Add new item")  
Right click the project name again and select `Add\New Item...`. Select `Empty Management Pack Fragment` and set the fragment name to `RootFolder`. Click `Add`. The fragment is added and opened.

<br />
Right-click between the `<ManagementPackFragment>` tags and select `Insert
snippet`. Choose `MPAuthoring\Presentation` and select `Folder`. The snippet is inserted. 

<br />
![Enter MPID](images/MP.RootFolder.png "Enter MPID and folder ID.")  
Enter the MPID and press `tab`. Leave Root and just press `tab` again.  

<br />
![Enter folder name](images/MP.RootFolderDisplayName.png "Enter folder name.")  
Set the folder display name. This is shown in the Operations Console and is usually the same as the management pack display name. Press `enter` to stop editing the snippet.

<br />
Click `Save all`.


<footer>
Version: 1.0<br />
Last updated: 2015-06-11 15:00:00<br />
</footer>
