# MP Authoring Snippets Guides
## New Monitor, Windows Service
>**Before you begin:** Before creating a new monitor you need to decide on a monitor ID and a display name. 
>  
>For more information, consult the *Management Pack Content* document, section *Workflow/Element naming*.  
>
>[Monitor naming](monitornaming.html "")
    
<br />    
If the project is not open in Visual Studio, open it.
Find the folder for the class that you want to create a monitor for.  

<br />
![Add new item](images/AddNewItem.png "Add new item")  
Right-click the folder and choose `Add\New Item...`.  
In the list, select `Empty Management Pack Fragment`. 

<br />  
![Enter fragment name](images/Monitor.WindowsService.FragmentName.png "Enter fragment name")  
Enter a name for the fragment. This should be the same as as the description part of the monitor name plus `UnitMonitor`. So if the monitor description is `Spooler` the new fragment should be named `SpoolerUnitMonitor`. Click `Add`. The fragment is created and opened.
>Note: Since spaces can't be used in the ID, write the service name without spaces. Then update the *<ServiceName>* tag under *<Configuration>* with the correct name, containing spaces.  
   
<br />
![Pick snippet](images/Monitor.WindowsService.Snippets.png "Pick snippet")  
Right-click between the `<ManagementPackFragment>` tags and select `Insert
snippet`. Choose `MPAuthoring\Monitors\Windows Service\`. Depending on whether you want an alert or not, choose the correct snippet.  The code is inserted.
  
<br />
![Enter MPID and service name](images/Monitor.WindowsService.MPID.png "Enter MPID and service name")  
Enter the MPID and press tab.  
Enter the Service  name. This must be the name of the service, not the display name. Press `tab`.
>Note: Since spaces can't be used in the ID, write the service name without spaces. Then update the *ServiceName* tag under *Configuration* with the correct name, containing the spaces. The named entered in the *ServiceName* tag is whats used to find the service on the monitored computer.

<br />
![Enter target class](images/Monitor.TargetClass.png "Enter target class")  
Enter the target class for the monitor. Press `Backspace` and then `Ctrl+Space` to use intellisense. Press `tab`. 

<br />
![Enter parent monitor](images/Monitor.ParentMonitor.png "Enter parent monitor")  
Select parent monitor. It default to the Availability Roll Up monitor. Press `Backspace` and then `Ctrl+Space` to use Intellisense. Press `tab`.

<br />
![Enter host](images/Monitor.Host.png "Enter host")  
Enter the path to the NetworkName property. If the class is hosted by Windows Computer (i.e. a Computer Role or Local Application), just press `tab` to leave the `Host/` in the path. If you used any other base class you have to modify it. Press `tab`  

<br />
![Enter knowledge](images/Monitor.Knowledge.png "Enter knowledge")  
Enter knowledge for the monitor.  
Enter a short summary of what the monitor does, the cause that made it change state, any configuration and how to resolve it.

<br />
Press `enter` to stop editing. Check the display strings, Display Name and Description, to see that they look ok.   

<br />
The monitor is now done. Save the file/project.


<footer>
Version: 1.0<br />
Last updated: 2015-06-11 15:00:00<br />
</footer>
