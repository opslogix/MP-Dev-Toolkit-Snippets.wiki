# Management Pack Content
## Rule naming
The ID of a rule depends on what type of rule it is. 

### Rule ID
The Rule Id is made up of the following parts.

![Application MPID](images/rulenaming.png "")  
The different parts are separated with dots.

<table>
	<tr>
    	<th style="width:35%";>Part</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>Prefix</td>
		<td>Required. <br /><br />
			This is the management pack ID. This must be included to make the rule ID unique in the management group. To learn more about MPID, see <a href="managementpacknaming.html">Management pack naming</a>
		</td>
	</tr>
	<tr>
		<td>Description</td>
		<td>Required.<br /><br />
			This is a description of the rule.
		</td>
	</tr>
	<tr>
		<td>Rule Type</td>
		<td>Required.<br /><br />
			This is the type of rule. Possible values are <em>Alert</em> or <em>Collection</em>.
		</td>
	</tr>
	<tr>
		<td>Suffix</td>
		<td>Required.<br /><br />
			This should be <em>Rule</em>.
		</td>
	</tr>
</table>


<br />
Using the table above we get the following examples:

<table>
	<tr>
    	<th style="width:20%">Rule Type</th>
		<th style="width:40%">Rule Information</th>
		<th>Rule ID (MPID left out)</th>
	</tr>
	<tr>
		<td>Collection Rule</td>
		<td>Collects temperature values from a temperature sensor.</td>
		<td>MPID.Temperature.Collection.Rule</td>
	</tr>
	<tr>
		<td>Alert</td>
		<td>Alerts if the following events are found:<br />
			Log: Application<br />
			EventID: 155, 156, 167
		</td>
		<td>MPID.SyncFailureEvents.Alert.Rule</td>
	</tr>
	<tr>
		<td>Eventlog</td>
		<td>Collect the following event:<br />
			Log: Application<br />
			EventID: 1432
		</td>
		<td>MPID.ApplicationEventID1432.Collection.Rule</td>
	</tr>
</table>




<br />
### Display name
The rule display name is harder to set any fixed rules for. The display name is what is shown in the Operations Console.

Based on the examples above the following display names coud be used.

<table>
	<tr>
    	<th>Rule ID (MPID left out)</th>
		<th>Display Name</th>
	</tr>
	<tr>
		<td>MPID.SyncFailureEvents.Alert.Rule</td>
		<td>Synchronisation failure</td>
	</tr>
	<tr>
		<td>MPID.Temperature.Collection.Rule</td>
		<td>Collect temperature value</td>
	</tr>
</table>
 

<br />
---
<footer>
Version: 1.0<br />
Last updated: 2015-06-11 15:00:00<br />
</footer>
