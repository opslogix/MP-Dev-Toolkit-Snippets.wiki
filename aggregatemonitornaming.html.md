# Management Pack Content
## Aggregate Rollup Monitor naming

### Monitor ID
The Aggregate Rollup Monitor Id is made up of the following parts.

![Application MPID](images/aggregatemonitornaming.png "")  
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
			This is a description of the monitor. This should make it clear what the monitor does, what is it that rolls up to it. The description cannot contain any spaces. 
		</td>
	</tr>
		<tr>
		<td>Suffix</td>
		<td>Required.<br /><br />
			This should be <em>AggregateMonitor</em>.
		</td>
	</tr>
</table>

<br />
Using the table above we get the following examples:

<table>
	<tr>
		<th style="width:40%">Monitor Information</th>
		<th>Monitor ID (MPID left out)</th>
	</tr>
	<tr>
		<td>This monitor is used to group together a number of monitors monitoring the services for an application.</td>
		<td>MPID.ServicesRollUp.AggregateMonitor</td>
	</tr>
	<tr>
		<td>This monitor is used to group monitors looking for sync failures</td>
		<td>MPID.SyncFailures.AggreagateMonitor</td>
	</tr>	
</table>




<br />
### Display name
The monitor display name is harder to set any fixed rules for. The display name is what is shown in the Health Explorer in the Operations Console and must be clear enought so that the operator knows whatÂ´s being rolled up, to make it easy to find the unit monitors.  

Based on the examples above the following display names coud be used.

<table>
	<tr>
    	<th>Monitor ID</th>
		<th>Display Name</th>
	</tr>
	<tr>
    	<td>MPID.ServicesRollUp.AggregateMonitor</td>
		<td>Services Roll up</th>
	</tr>
	<tr>
		<td>MPID.SyncFailures.AggreagateMonitor</td>
		<td>Sync Failues</td>
	</tr>
</table>
 



<footer>
Version: 1.0<br />
Last updated: 2015-06-11 15:00:00<br />
</footer>
