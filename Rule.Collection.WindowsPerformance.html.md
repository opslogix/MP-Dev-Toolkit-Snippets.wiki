# MP Authoring Snippets Guides
## New Collection rule, Windows Performance
>**Before you begin:** Before creating a new rule you need to decide on a rule ID and a display name. 
>  
>For more information, consult the *Management Pack Content* document, section *Workflow/Element naming*.  
>
>[Rule naming](rulenaming.html "")

<br />
If the project is not open in Visual Studio, open it.

>**Note:** If thereÂ´s no prior reference to the following management packs it must be added:  
>Right-click the References folder in the project and select `Add reference`. Browse to the management pack and select it. Verify that the aliases are the correct by checking properties on each reference: 
>
><table><tr><th>MP</th><th>Alias</th></tr>
><tr><td>System.Performance.Library</td><td>Perf</td></tr>
><tr><td>Microsoft.SystemCenter.DataWarehouse.Library</td><td>MSDL</td></tr>
></table>  

<br />
![Add new item](images/AddNewItem.png "Add new item")  
Find the folder for the class that you want to create a rule for. Right-click the folder and choose `Add\New Item...`.  In the list, select `Empty Management Pack Fragment`.

<br />
![Enter fragment name](images/Rule.Collection.WindowsPerformance.FragmentName.png "Enter fragment name")  
Enter a name for the fragment. This should be the same as as the description part of the rule name plus the word `CollectionRule`. So if the rule description is `TotalCPU` the new fragment should be named `TotalCPUCollectionRule`. Click Add. The fragment is created and opened.

<br />
![Pick snippet](images/Rule.Collection.Snippets.png "Pick snippet")  
Right-click between the `<ManagementPackFragment>` tags and select `Insert
snippet`. Choose `MPAuthoring\Rules\Collection Rules\` and select the SNMP Performance snippet.  
The code is inserted. 
  
<br />  
![Enter MPID and counter name](images/Rule.Collection.WindowsPerformance.MPID.png "Enter MPID and counter name")  
Enter the MPID and press `tab`.  
Enter the the description part of the rule name. Press `tab`.

<br />
![Enter target class](images/Rule.TargetClass.png "Enter target class")  
Enter the target class for the rule. Press `Backspace` and then `Ctrl+Space` to use intellisense. Press `tab`. 


<br />
![Enter computer name](images/Rule.Collection.WindowsPerformance.ComputerName.png "Enter computer name.")  
Enter the path to the NetworkName property. If the class is hosted by Windows Computer (i.e. a Computer Role or Local Application), just press `tab` to leave the `Host/` in the path. If you used any other base class you have to modify it. Press `tab`  
  
<br />
![Enter configuration ](images/Rule.Collection.WindowsPerformance.Configuration.png "Enter configuration")  
Enter the Object name and press `tab`. The Counter name and press `tab`. Enter the instance name and press `tab`. Enter if all instances should be collected (true or false). Press `tab`.
  
<br />
![Enter frequency](images/Rule.Collection.WindowsPerformance.Frequency.png "Enter frequency")  
Enter the Object name and press `tab`. The Counter name and press `tab`. Enter the instance name and press `tab`. Enter if all instances should be collected (true or false). Press `tab`.

<br />
![Enter the rule display name](images/Rule.Collection.DisplayName.png "Enter the rule display name")  
Enter the rule display name and description. Press `tab`
  
<br />
Press `enter` to stop editing. The monitor is now done.  
Save the file/project.

<footer>
Version: 1.0<br />
Last updated: 2015-06-11 15:00:00<br />
</footer>
