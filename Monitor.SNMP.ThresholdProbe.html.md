# MP Authoring Snippets Guides
## New Monitor, SNMP Threshold Probe
>**Before you begin:** Before creating a new monitor you need to decide on a monitor ID and a display name. 
>  
>For more information, consult the *Management Pack Content* document, section *Workflow/Element naming*.  
>
>[Monitor naming](monitornaming.html "")   

<br />
If the project is not open in Visual Studio, open it.

>**Note:** If thereÂ´s no prior reference to the following management packs it must be added:  
>*System.NetworkManagement.Library*  
>*System.NetworkManagement.Monitoring*
>*System.Performance.Library*  
>*System.Snmp.Library*  
>Right-click the References folder in the project and select `Add reference`. Browse to the management pack and select it. Verify that the aliases are the following: 
>
><table>
><tr><th>MP</th><th>Alias</th></tr>
><tr><td>System.NetworkManagement.Library</td><td>SNL</td></tr>
><tr><td>System.NetworkManagement.Monitoring</td><td>SNM</td></tr>
><tr><td>System.Performance.Library</td><td>SPL</td></tr>
><tr><td>System.Snmp.Library</td><td>SSL</td></tr>
></table>  

 
<br />
![Add new item](images/AddNewItem.png "Add new item")  
Find the folder for the class that you want to create a monitor for. Right-click the folder and choose `Add\New Item...`.  In the list, select `Empty Management Pack Fragment`.  

<br />  
![Enter fragment name](images/Monitor.SNMP.FragmentName.png "Enter fragment name")  
Enter a name for the fragment. This should be the same as as the description part of the monitor name plus the word `UnitMonitor`. So if the monitor description is `TemperatureSensor` the new fragment should be named `TemperatureSensorUnitMonitor`. Click Add. The fragment is created and opened.
  
![Pick snippet](images/Monitor.SNMP.Snippets.png "Pick snippet")  
Right-click between the `<ManagementPackFragment>` tags and select `Insert
snippet`. Choose `MPAuthoring\Monitors\SNMP Monitors\SNMP Threshold Probe, Unit Monitor`.
The code is inserted.
  
<br />  
![Enter MPID and counter name](images/Monitor.SNMP.Threshold.MPID.png "Enter MPID and counter name")  
Enter the MPID and press `tab`.  
Enter the Counter name. Note that this is usually the description part of the monitor name. Press `tab`.
  
<br />
![Enter error operator](images/Monitor.SNMP.Threshold.ErrorOperator.png "Enter error operator")  
Enter the operator for the Error expression. This is used to compare against the threshold (which is configured later) to determin of the monitor is unhealthy. Defaults to `GreaterEqual`. Hoover the mouse over the operator to see possible values.


<br />
![Enter error operator](images/Monitor.SNMP.Threshold.SuccessOperator.png "Enter error operator")  
Enter the operator for the Success expression. This is used to compare against the threshold (which is configured later) to determin of the monitor is healthy. Defaults to `Less`. Hoover the mouse over the operator to see possible values.

<br />
![Enter parent monitor](images/Monitor.SNMP.ParentMonitor.png "Enter parent monitor")  
Select parent monitor. It default to the Availability Roll Up monitor. Press `Backspace` and then `Ctrl+Space` to use Intellisense. Press `tab`.
  
<br />
![Enter configuration](images/Monitor.SNMP.Configuration.png "Enter configuration")  
Enter the configuration fields. Press `tab`
>**Note**: The OID must start with a dot (.).
  
<br />
![Enter knowledge](images/Monitor.Knowledge.png "Enter knowledge")  
Enter knowledge for the monitor.  
Enter a short summary of what the monitor does, the cause that made it change state, any configuration and how to resolve it.

<br />
Press `enter` to stop editing. Check the display strings, Display Name and Description, to see that they look ok.   

<br />
The monitor is now done. Save the file/project..

<footer>
Version: 1.0<br />
Last updated: 2015-06-11 15:00:00<br />
</footer>
