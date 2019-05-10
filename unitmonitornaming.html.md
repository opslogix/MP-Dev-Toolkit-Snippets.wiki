# Management Pack Content
## Unit Monitor naming
The ID of a unit monitor depends on what type of unit monitor it is. There is a general convention used for most unit monitors and a number of more specific depending on type, to make the ID/Display name clearer. 

### Monitor ID
The Unit Monitor Id is made up of the following parts.

![Application MPID](images/monitornaming.png "")  
The different parts are separated with dots.

<table>
	<tr>
    	<th style="width:35%";>Part</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>MPID</td>
		<td>Required. <br /><br />
			This is the management pack ID. This must be included to make the monitor ID unique in the management group. To learn more about MPID, see <a href="managementpacknaming.html">Management pack naming</a>
		</td>
	</tr>
	<tr>
		<td>Description</td>
		<td>Required.<br /><br />
			This is a description of the monitor. How to format this differs between the monitor types. See table below. 
		</td>
	</tr>
	<tr>
		<td>Monitor Type</td>
		<td>Required.<br /><br />
			This is a description of the unit monitor type. See table below.</em>.
		</td>
	</tr>
	<tr>
		<td>Suffix</td>
		<td>Required.<br /><br />
			This should be <em>UnitMonitor</em>.
		</td>
	</tr>
</table>

<br />
The following table describes the different monitor types.

<table>
	<tr>
    	<th style="width:40%";>Type of monitor</th>
		<th>Monitor Description</th>
		<th>Monitor Type</th>
	</tr>
	<tr>
		<td><strong>Windows Service Monitor</strong></td>
		<td>Use the name of monitored service. Remove all white spaces and special characters, only letters and numbers.</td>
		<td>WindowsService</td>		
	</tr>
	<tr>
		<td><strong>Eventlog Monitor</strong></td>
		<td>The description should give a hint on what kind of events that are being monitored.
			If itâ€™s a single event id then include the event log and event id in the description. 
		<td>Eventlog</td>
		</td>
	</tr>
	<tr>
		<td><strong>Windows Process Monitor</strong></td>
		<td>The process name without the file extension should be used.</td>
		<td>WindowsProcess</td>
	</tr>
	<tr>
		<td><strong>Windows Script Monitor</strong></td>
		<td>Short description on what the script does. Or the script name if thatâ€™s clear 	enough to understand what the script does.
		</td>
		<td>Script</td>
	</tr>
	<tr>
		<td><strong>Windows Performance Monitor</strong></td>
		<td>
		</td>
		<td>WindowsPerformance</td>
	</tr>
	<tr>
		<td><strong>SNMP Probe</strong></td>
		<td>Use the name or a description of the counter being sampled.</td>
		<td>SNMPProbe</td>
	</tr>
</table>

<br />
Using the table above we get the following examples:

<table>
	<tr>
    	<th style="width:20%">Monitor Type</th>
		<th style="width:40%">Monitor Information</th>
		<th>Monitor ID (MPID left out)</th>
	</tr>
	<tr>
		<td>Windows Service.UnitMonitor</td>
		<td>Name: Spooler</td>
		<td>MPID.Spooler.WindowsService.UnitMonitor</td>
	</tr>
	<tr>
		<td>Eventlog</td>
		<td>Log: Application<br />
			EventID: 155, 156, 167
		</td>
		<td>MPID.SyncFailure.Eventlog.UnitMonitor</td>
	</tr>
	<tr>
		<td>Eventlog</td>
		<td>Log: Application<br />
			EventID: 1432
		</td>
		<td>MPID.ApplicationEventID1432.Eventlog.UnitMonitor</td>
	</tr>
	<tr>
		<td>Windows Process</td>
		<td>Process name: ulisa.exe</td>
		<td>MPID.ulisa.WindowsProcess.UnitMonitor</td>
	</tr>
	<tr>
		<td>Windows Process</td>
		<td>Process name: notepad.exe</td>
		<td>MPID.notepad.WindowsProcess.UnitMonitor</td>
	</tr>
	<tr>
		<td>Script</td>
		<td>Script name: ConnectionTestAppServer.ps1</td>
		<td>MPID.ConnectionTestAppServer.Script.UnitMonitor</td>
	</tr>
	<tr>
		<td>Script</td>
		<td>Script name: CheckOutputFiles.ps1</td>
		<td>MPID.CheckOutputFiles.Script.UnitMonitor</td>
	</tr>
	<tr>
		<td>SNMP Probe</td>
		<td>Counter name: Temperature</td>
		<td>MPID.Temperature.SNMPProbe.UnitMonitor</td>
	</tr>
</table>




<br />
### Display name
The monitor display name is harder to set any fixed rules for. The display name is what is shown in the Health Explorer in the Operations Console and must be clear enought so that the operator knows whatÂ´s being monitored.  

Based on the examples above the following display names coud be used.

<table>
	<tr>
    	<th>Monitor ID (MPID left out)</th>
		<th>Display Name</th>
	</tr>
	<tr>
		<td>MPID.Spooler.WindowsService.UnitMonitor</td>
		<td>Spooler Service</td>
	</tr>
	<tr>
		<td>MPID.SyncFailure.Eventlog.UnitMonitor</td>
		<td>Synchroniation Failure</td>
	</tr>
	<tr>
		<td>MPID.ApplicationEventID1432.Eventlog.UnitMonitor</td>
		<td>Application, EventID 1432<br /><br />
			<em>This is not a very good display name. A name like this makes it hard for the operators to know what went wrong. Try to come up with a more descriptive name. For example: Connection Failure.		
		</td>
	</tr>
	<tr>
		<td>MPID.ulisa.WindowsProcess.UnitMonitor</td>
		<td>Ulisa process</td>
	</tr>
	<tr>
		<td>MPID.notepad.WindowsProcess.UnitMonitor</td>
		<td>Notepad Process</td>
	</tr>
	<tr>
		<td>MPID.ConnectionTestAppServer.Script.UnitMonitor</td>
		<td>Connection  Test</td>
	</tr>
	<tr>
		<td>MPID.CheckOutputFiles.Script.UnitMonitor</td>
		<td>Output files</td>
	</tr>
	<tr>
		<td>MPID.Temperature.SNMPProbe.UnitMonitor</td>
		<td>Temperature</td>
	</tr>
</table>
 



<footer>
Version: 1.0<br />
Last updated: 2015-06-11 15:00:00<br />
</footer>
