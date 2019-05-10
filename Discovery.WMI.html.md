# MP Authoring Snippets Guides
## New Discovery, Registry
>**Before you begin:** Before creating a new discovery you need to decide on a discovery ID and a display name. You should also think about what properties you should discover for the class.
>  
>For more information, consult the *Management Pack Content* document, section *Workflow/Element naming*.  
>
>[Discovery naming](discoverynaming.html "")
    
<br />    
If the project is not open in Visual Studio, open it.  
Find the folder for the class that you want to discover.

<br />
![Add new item](images/AddNewItem.png "Add new item")  
Right-click the folder and choose `Add\New Item...`.  
In the list, select `Empty Management Pack Fragment`.  

<br />  
![Enter fragment name](images/Discovery.FragmentName.png "Enter fragment name")  
Enter a name for the fragment. This should be the same the folder with the addition of `Discovery`.  So if the folder name is `ApplicationServerComputerRole` the new fragment should be named `ApplicationServerComputerRoleDiscovery`. Click `Add`. The fragment is created and opened.

<br />
![Choose snippet](images/Discovery.WMI.Snippets.png "Choose the snippet")  
Right-click between the `<ManagementPackFragment>` tags and select `Insert
snippet`. Choose `MPAuthoring\Discoveries`. Then choose which type of class you want to discover (Computer Role, Local Application, Application Component). And lastly, choose the WMI  snippet with the correct number of properties.
  
The snippet is inserted. Follow the appropriate instructions below.


[Computer Role](#ComputerRole)  
[Local Application](#LocalApplication)  
[Application Component](#ApplicationComponent)

<br />
---
### <a name="ComputerRole"></a>Computer Role
![Enter MPID](images/Discovery.MPID.png "Enter MPID")  
Enter the MPID and press tab. Enter the description part of the class name. This should be the same name as the fragment where the class was defined. Press `tab`.

<br />
*If you have choosen a snippet for a class with one or more properties, do the following 
step for each property. Otherwise, skip this stepp and continue with WMI Namespace.*  
  
![Enter property name](images/Discovery.Property.png "Enter property name")  
Enter the name for the first property. To use Intellisense, press `Backspace` and then `Ctrl+Space` and select the correct one. Press `tab`. *Repeat this for each property of your class.*  
  

<br />
![Enter WMI namespace](images/Discovery.WMI.NameSpace.png "Enter WMI namespace")  
Enter the WMI namespace or accept the default value. Press `tab`.  

<br />
![Enter WMI query](images/Discovery.WMI.Query.png "Enter WMI query")  
Enter the WMI query. Press `tab`.  

<br />
![Enter MPID](images/Discovery.Frequency.png "Enter MPID")   
Enter the frequency in seconds with which the discovery should run. Press `tab`.

<br />
*If you have choosen a snippet for a class with one or more properties, do the following 
step for each property. Otherwise, skip this stepp and continue with WMI Namespace.*    

![Enter FieldName](images/Discovery.WMI.FieldName.png "Enter FieldName")   
For each property, enter the name of the field returned from the query. Press `tab`. *Repeat this for each property of your class*.  

<br />  
Press enter to stop editing. The discovery is now done.  
Save the file/project.

<br />
---
### <a name="LocalApplication"></a>Local Application
![Enter MPID](images/Discovery.MPID.png "Enter MPID")  
Enter the MPID and press tab. Enter the description part of the class name. This should be the same name as the fragment where the class was defined. Press `tab`.

<br />
*If you have choosen a snippet for a class with one or more properties, do the following 
step for each property. Otherwise, skip this stepp and continue with WMI Namespace.*  
  
 
![Enter property name](images/Discovery.Property.png "Enter property name")  
Enter the name for the first property. To use Intellisense, press `Backspace` and then `Ctrl+Space` and select the correct one. Press `tab`. *Repeat this for each property of your class.*  
  

<br />
![Enter WMI namespace](images/Discovery.WMI.NameSpace.png "Enter WMI namespace")  
Enter the WMI namespace or accept the default value. Press `tab`.  

<br />
![Enter WMI query](images/Discovery.WMI.Query.png "Enter WMI query")  
Enter the WMI query. Press `tab`.  

<br />
![Enter MPID](images/Discovery.Frequency.png "Enter MPID")   
Enter the frequency in seconds with which the discovery should run. Press `tab`.

<br />
*If you have choosen a snippet for a class with one or more properties, do the following 
step for each property. Otherwise, skip this stepp and continue with WMI Namespace.*    

![Enter FieldName](images/Discovery.WMI.FieldName.png "Enter FieldName")   
For each property, enter the name of the field returned from the query. Press `tab`. *Repeat this for each property of your class*.  

<br />  
Press enter to stop editing. The discovery is now done.  
Save the file/project.

<br />

---
### <a name="ApplicationComponent"></a>Application Component
![Enter MPID](images/Discovery.MPID.png "Enter MPID")  
Enter the MPID and press tab. Enter the description part of the class name. This should be the same name as the fragment where the class was defined. Press `tab`.

<br />
![Enter Target class](images/Discovery.WMI.Target.png "Enter Target lass")  
Enter the target class. To use Intellisense, press `Backspace` and then `Ctrl+Space`. Press `tab`.

<br />
*If you have choosen a snippet for a class with one or more properties, do the following 
step for each property. Otherwise, skip this stepp and continue with Host.*  
 
![Enter property name](images/Discovery.Property.png "Enter property name")  
Enter the name for the first property. To use Intellisense, press `Backspace` and then `Ctrl+Space` and select the correct one. Press `tab`. *Repeat this for each property of your class.*  


<br />
![Enter host](images/Discovery.WMI.Host.png "Enter host")  
Enter the correct host path to the NetworkName property. If Windows.Computer is used as a target class remoce the "Host/" from the path. The number of "Host" entries is determined by how your application component is hosted. Press `tab`.    

<br />
![Enter WMI namespace](images/Discovery.WMI.NameSpace.png "Enter WMI namespace")  
Enter the WMI namespace or accept the default value. Press `tab`.  

<br />
![Enter WMI query](images/Discovery.WMI.Query.png "Enter WMI query")  
Enter the WMI query. Press `tab`.  

<br />
![Enter MPID](images/Discovery.Frequency.png "Enter MPID")   
Enter the frequency in seconds with which the discovery should run. Press `tab`.

<br />
![Enter display name](images/Discovery.DisplayName.png "Enter display name")   
Enter the how the display name of the discovered object should be popluated. Defaults to the same as the server name. 
>**Note**: Verify the path to the property if the default is used. The number of Host in the path is dependent on the target class. It should match what was entered in the Namespace tag.  

Press `tab`. 

<br />
*If you have choosen a snippet for a class with one or more properties, do the following 
step for each property. Otherwise, skip this stepp and continue with WMI Namespace.*    

![Enter FieldName](images/Discovery.WMI.FieldName.png "Enter FieldName")   
For each property, enter the name of the field returned from the query. Press `tab`. *Repeat this for each property of your class*.  

<br />  
Press enter to stop editing. The discovery is now done.  
Save the file/project.

<br />

<footer>
Version: 1.0<br />
Last updated: 2015-06-11 15:00:00<br />
</footer>
