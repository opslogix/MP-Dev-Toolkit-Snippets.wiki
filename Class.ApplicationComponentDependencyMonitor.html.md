# MP Authoring Snippets Guides
## New Class, ApplicationComponent
>**Before you begin:** Before creating a new class you need to decide on a class ID and a display name. You should also think about if your class should have any properties.
>  
>For more information, consult the *Management Pack Content* document, section *Workflow/Element naming*.  
>
>[Class naming](classnaming.html "")  
   
<br />    
If the project is not open in Visual Studio, open it.  

<br />
Right-click the project name in the solution explorer and choose `Add\New folder`. The name of the folder should be same as the description part of the Class ID. So if the full Class ID is `MyCompany.TestMP.3.0.ExportServiceApplicationComponent.Class`, the folder would be named `ExportServiceApplicationComponent`.
  
<br />  
![Add new item](images/AddNewItem.png "Add new item")  
Right-click the new folder and choose `Add\New Item...`.  
In the list, select `Empty Management Pack Fragment`.
  
<br />  
![Enter fragment name](images/Class.ApplicationComponent.FragmentName.png "Enter fragment name")  
Enter a name for the fragment. This should be the same as the folder you created before. Click `Add`. The fragment is created and opened.
 
<br />
![Choose snippet](images/Class.ApplicationComponent.Snippets.png "Choose the snippet")  
Right-click between the `<ManagementPackFragment>` tags and select `Insert
snippet`. Choose `MPAuthoring\Classes\Application Component`. Depending on how many properties the class should have, choose the corresponding Computer Role snippet. 
>Pick the with the dependency monitor. If you don't want a dependency monitor, thereÂ´s a seperate snippet/guide for that.  
  
The code is inserted.

<br />  
![Enter MPID and class name](images/Class.ApplicationComponent.MPID.png "Enter MPID and ClassName")  
Enter the MPID and press `tab`.  
Enter the class name. This is the description part of the class ID and should be the same as the folder you created.

 
Press `tab`.

<br />
*If you have choosen a snippet for a class with one or more properties, do the following 
step for each property. Otherwise, skip this stepp and continue with Source Class Name.*
  
![Enter property name](images/Class.PropertyName.png "Enter property name")  
Enter the name of the property and press `tab`. Choose a type for the property. If it is a string, just press `tab`. Otherwise, press `Backspace` and then press `Ctrl-Space`. A list of possible types are shown. Pick one and press `enter`. Press `tab`. 
*Repeat this for each property.*
  
<br />
![Enter property name](images/Class.ApplicationComponent.Relationship.png "Enter property name")  
Enter the description part of the name for the source class for the relationship. This is the class that is hosting the application component. The name entered here is only used to clarify the relationship. ItÂ´s not used to create the relationship.   
  
For example, if the application component is to be hosted by the `Microsoft.Windows.Computer`, enter `WindowsComputer`. Or if you created another class called `MyCompany.TestMP.3.0.IntegrationServerComputerRole.Class`, enter `IntegrationServerComputerRole`. Or remove the base class from the description and just enter 'IntergationServer'. All of these examples makes it fairly easy to understand which class is the source class.  

Press `tab`.  
  
<br />
![Enter source class ID](images/Class.ApplicationComponent.SourceClassId.png "Enter source class ID")  
Enter the class ID of the source class. This is the full ID of the source class and is used to create the relationship. To use intellisense, press `Backspace` and then `Ctrl+Space`.  
  
Press `tab`.

<br />
![Enter parent monitor](images/Class.ApplicationComponent.ParentMonitorID.png "Enter parent monitor")  
Enter the ID of the parent monitor. This is under which aggregate rollup monitor the dependency monitor will show up. Press `Backspace` and `Ctrl+Space` to use Intellisense. 

Press `tab`.  

<br />
![Enter member monitor](images/Class.ApplicationComponent.MemberMonitorID.png "Enter member ID")  
Enter the ID of the member monitor. This is the monitor that the dependency monitor will depend on. It will mirror this monitors health.  

Press `tab`. 

<br />
![Enter display name and description](images/Class.DisplayName.png "Enter display name and description")  
Enter the Class display name you decided on earlier. The class description is automatically generated from the display name. Press `tab`.
  
<br />
*If you have choosen a snippet for a class with one or more properties, do the following 
step for each property. Otherwise, skip this and continue to the last step.*

![Enter property description](images/Class.PropertyDescription.png "Enter property description")  
The property name is automatically entered as display name. But enter a short description of the property and press `tab`. *Repeat this for each property*.

<br />
![Enter monitior description](images/Class.ApplicationComponent.DependencyMonitorDescription.png "Enter monitor description")  
Enter a short description of the dependency monitor.

<br />
Press `enter` to stop editing the snippet. The class has now been created.  
Save the file/project.

<footer>
Version: 1.0<br />
Last updated: 2015-06-11 15:00:00<br />
</footer>
