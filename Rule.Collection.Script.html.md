# MP Authoring Snippets Guides
## New Collection rule, Script Performance
>**Before you begin:** Before creating a new rule you need to decide on a rule ID and a display name. 
>  
>For more information, consult the *Management Pack Content* document, section *Workflow/Element naming*.  
>
>[Rule naming](rulenaming.html "")

<br />
If the project is not open in Visual Studio, open it.

<br />
![Add new item](images/AddNewItem.png "Add new item")  
Find the folder for the class that you want to create a rule for. Right-click the folder and choose `Add\New Item...`.  In the list, select `Empty Management Pack Fragment`.

<br />
![Enter fragment name](images/Rule.Collection.WindowsPerformance.FragmentName.png "Enter fragment name")  
Enter a name for the fragment. This should be the same as as the description part of the rule name plus the word `CollectionRule`. So if the rule description is `UserConnections` the new fragment should be named `UserConnectionsCollectionRule`. Click Add. The fragment is created and opened.

<br />
![Pick snippet](images/Rule.Collection.Snippets.png "Pick snippet")  
Right-click between the `<ManagementPackFragment>` tags and select `Insert
snippet`. Choose `MPAuthoring\Rules\Collection Rules\` and select the Script Performance snippet.  
The code is inserted. 
  
<br />  
![Enter MPID and counter name](images/Rule.Collection.Script.MPID.png "Enter MPID and counter name")  
Enter the MPID and press `tab`.  
Enter the the description part of the rule name. Press `tab`.

<br />
![Enter script name](images/Rule.Collection.Script.ScriptName.png "Enter script name")  
Enter the name of the script. Press `tab`.

> Note: The script should be placed in the projects script folder.  


<br />
![Enter timeout](images/Rule.Collection.Script.Timeout.png "Enter timeout.")  
Enter the timeout in seconds. Press `tab`.  
  
<br />
![Enter configuration ](images/Rule.Collection.WindowsPerformance.Configuration.png "Enter configuration")  
Enter the Object name and press `tab`. The Counter name and press `tab`. Enter the instance name and press `tab`. Enter if all instances should be collected (true or false). Press `tab`.
  
<br />
![Enter target](images/Rule.Collection.Script.Target.png "Enter target")  
Enter the target class. To use intellisense, press `Backspace` and then `Ctrl+Space`.
Press `tab`. 

<br />
![Enter configuration](images/Rule.Collection.Script.Configuration.png "Enter configuration")
Enter the rule configuration. Press `tab`.
  
<br />
![Enter the rule display name](images/Rule.Collection.DisplayName.png "Enter the rule display name")  
Enter the rule display name and description. Press `tab`
  
<br />
Press `enter` to stop editing. The monitor is now done.  
Save the file/project.

<footer>
Version: 1.0<br />
Last updated: 2015-06-11 15:00:00<br />
