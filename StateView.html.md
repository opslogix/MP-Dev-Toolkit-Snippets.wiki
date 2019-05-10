# MP Authoring Snippets Guides
## New View, State view
>**Before you begin:** Before creating a new view you need to decide on a view ID and a display name.
>  
>For more information, consult the *Management Pack Content* document, section *Workflow/Element naming*.  
>
>[View naming](viewnaming.html "")  

<br />
If the project is not open in Visual Studio, open it.  
Find the folder for the class that you want to create a view for.

<br />
![Add new item](images/AddNewItem.png "Add new item")  
Right-click the folder and choose `Add\New Item...`.  
In the list, select `Empty Management Pack Fragment`. 
 
<br />  
![Enter fragment name](images/StateView.FragmentName.png "Enter fragment name")  
Enter a name for the fragment.  This should be the same the folder with the addition of `StateView`.  So if the folder name is `ExportServiceApplicationComponent` the new fragment should be named `ExportServiceApplicationComponentStateView`. Click `Add`. The fragment is created and opened.

<br />
![Pick snippet](images/StateView.Snippets.png "Pick snippet")  
Right-click between the `<ManagementPackFragment>` tags and select `Insert
snippet`. Choose `MPAuthoring\Presentation`. Depending on how you want to scope it (only class or class and group) choose the correct snippet.
  
The snippet is inserted.

<br />
![Enter MPID](images/StateView.MPID.png "Enter MPID")  
Enter the MPID and press tab. Enter the description part of the class name. This should be the same name as the fragment where the class is defined. Press `tab`.

<br />
![Enter target class](images/StateView.Target.png "Enter target class")  
Enter the target class. To use Intellisense, press `Backspace` and then `Ctrl+Space`. Then Press `tab`.

<br />
*If you picked to filter the view on a group do the following. Otherwse, skip this step.*

![Enter group name](images/StateView.groupName.png "Enter group name")  
Enter the name of the group to filter the view on. The group needs to be defined in the same management pack. Note that the snippet adds MPID and .Group to the id, so you only have to add the name of the group. Press `tab`.

<br />
![Enter folder](images/View.Folder.png "Enter folder")  
Enter the folder. To use Intellisense, press `Backspace` and then `Ctrl+Space`. Then Press `tab`.

<br />
![Enter display name](images/View.DisplayName.png "Enter display name")  
Enter display name of the view. This is whatÂ´s shown in the Operations Console. 

<br />
Press `enter` to stop editing. The view is now done.  
Save the file/project.


<footer>
Version: 1.0<br />
Last updated: 2015-06-11 15:00:00<br />
</footer>












