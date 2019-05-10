# MP Authoring Snippets Guides
## New Collection rule, SNMP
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
><tr><td>System.NetworkManagement.Library</td><td>SNL</td></tr>
><tr><td>System.Snmp.Library</td><td>SSL</td></tr>
><tr><td>Microsoft.SystemCenter.DataWarehouse.Library</td><td>MSDL</td></tr>
><tr><td>System.Performance.Library</td><td>Perf</td></tr>
></table>  

<br />
![Add new item](images/AddNewItem.png "Add new item")  
Find the folder for the class that you want to create a rule for. Right-click the folder and choose `Add\New Item...`.  In the list, select `Empty Management Pack Fragment`.

<br />
![Enter fragment name](images/Rule.Collection.SNMP.FragmentName.png "Enter fragment name")  
Enter a name for the fragment. This should be the same as as the description part of the rule name plus the word `CollectionRule`. So if the rule description is `TemperatureSensor` the new fragment should be named `TemperatureSensorCollectionRule`. Click Add. The fragment is created and opened.

<br />
![Pick snippet](images/Rule.Collection.Snippets.png "Pick snippet")  
Right-click between the `<ManagementPackFragment>` tags and select `Insert
snippet`. Choose `MPAuthoring\Rules\Collection Rules\` and select the SNMP Performance snippet.  
The code is inserted. 
  
<br />  
![Enter MPID and counter name](images/Rule.Collection.SNMP.MPID.png "Enter MPID and counter name")  
Enter the MPID and press `tab`.  
Enter the Counter name. Note that this is usually the description part of the rule name. Press `tab`.

<br />
![Enter target class](images/Rule.TargetClass.png "Enter target class")  
Enter the target class for the rule. Press `Backspace` and then `Ctrl+Space` to use intellisense. Press `tab`. 


<br />
![Enter rule configuration](images/Rule.Collection.SNMP.Configuration.png "Enter rule configuration.")  
Enter the configuration for the rule. Press `tab`.
  
<br />
![Enter OID](images/Rule.Collection.SNMP.OID.png "Enter OID")  
Enter the OID for the counter. Press `tab`
>**Note**: The OID must start with a dot (.).

<br />
![Enter object name](images/Rule.Collection.SNMP.ObjectName.png "Enter object name")  
Enter the Object name and press `tab`. The Counter name is automatically set to the OID.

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
