# MP Authoring Snippets Guides
## New Discovery, Registry
>**Before you begin:** Before creating a new discovery you need to decide on a discovery ID and a display name.  
>For more information, consult the *Management Pack Content* document, section *Workflow/Element naming*.  
>
>[Discovery naming](discoverynaming.html "")
>
> The object that you want to discover must already have been discovered by the ordinary network monitoring.
    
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
![Choose snippet](images/Discovery.SNMP.Snippets.png "Choose the snippet")  
Right-click between the `<ManagementPackFragment>` tags and select `Insert
snippet`. Choose `MPAuthoring\Discoveries`. Then choose which type of class you want to discover (NetworkNode). And lastly, choose the SNMP snippet with the correct number of properties.

The snippet is inserted. 

<br />
![Enter MPID](images/Discovery.SNMP.MPID.png "Enter MPID")  
Enter the MPID and press tab. Enter the description part of the class name. This should be the same name as the fragment where the class was defined. Press `tab`.

<br />
![Enter OID](images/Discovery.SNMP.OID.png "Enter OID")  
Enter the System OID of the device. Press `tab`.

<br />
![Enter Display Name](images/Discovery.SNMP.Displayname.png "Enter Display Name")  
Enter the display name of the device. It defaults to the targets display name. Press `tab`.
>**Note:** This display name will replace the existing display name on the network device.

<br />
![Enter model](images/Discovery.SNMP.Model.png "Enter model")  
Enter the model name of the device. Press `tab`.
>**Note:** This model name will replace the existing model name on the network device.

<br />
Press `enter` to stop editing. The discovery is now done.  
Save the file/project.

<footer>
Version: 1.0<br />
Last updated: 2015-06-11 15:00:00<br />
</footer>


