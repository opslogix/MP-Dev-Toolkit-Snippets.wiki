# MP Authoring Snippets Guides
## New Class, Instance Group
>**Before you begin:** Before creating a new group you need to decide on a group ID and a display name.
>  
>For more information, consult the *Management Pack Content* document, section *Workflow/Element naming*.  
>
>[Group naming](groupnaming.html "")  

<br />
If the project is not open in Visual Studio, open it.    
 
>**Note:** If thereÂ´s no prior reference to the *Microsoft.SystemCenter.InstanceGroup.Library* management pack it must be added first. Right-click the References folder in the project and select `Add reference`. Browse to the management pack and select it. Verify that the alias is *MSIL*. 

<br /> 
Right-click the project and choose `Add\New folder`. The name of the folder
should be same as the description part of the Group ID. So if the full group ID is `MyCompany.TestMP.3.0.ExportServicesGroup.Class`, the folder would be named `ExportServicesGroup`.
  
<br />  
![Add new item](images/AddNewItem.png "Add new item")  
Right-click the new folder and choose `Add\New Item...`.  
In the list, select `Empty Management Pack Fragment`.  

<br />  
![Enter fragment name](images/Class.InstanceGroup.FragmentName.png "Enter fragment name")  
Enter a name for the fragment. Choose the same as the description part of the Group ID. So contiuning with the example above, the fragment name would be
`ExportServices`. Click Add. The fragment is created and opened.
 
<br />
![Choose snippet](images/Class.Group.Snippets.png "Choose the snippet")  
Right-click between the `<ManagementPackFragment>` tags and select `Insert
snippet`. Choose `MPAuthoring\Classes\Group`. Select `Instance Group`.
  
The code is inserted.

<br />  
![Enter MPID and class name](images/Class.InstanceGroup.MPID.png "Enter MPID and ClassName")  
Enter the MPID and press `tab`.  
Enter the group description. This should be the same as the folder you just created.  

Press `tab`.

<br />
![Enter display name and description](images/Class.InstanceGroup.DisplayName.png "Enter display name and description")  
Enter the group display name you decided on earlier. Press `tab`. Enter a short description of the group. Both the display name and description is shown in the Operations Console. Press `tab`.
   
<br />
Press `enter` to stop editing the snippet. The group has now been created.  
Save the file/project.

<footer>
Version: 1.0<br />
Last updated: 2015-06-11 15:00:00<br />
</footer>
