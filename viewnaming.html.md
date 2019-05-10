# Management Pack Content
## View naming
The ID of a view depends on what type of view it is, but the follow the same general guidlines. 

### View ID
The ID of the view is made up of four different parts, described below.  

![Application MPID](images/viewnaming.png "")  
The different parts are separated with dots. 

<table>
	<tr>
    	<th style="width:35%";>Part</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>MPID</td>
		<td>Required. <br /><br />
			This is the management pack ID. This must be included to make the class ID unique in the management group. To learn more about MPID, see <a href="managementpacknaming.html">Management pack naming</a>
		</td>
	</tr>
	<tr>
		<td>Description</td>
		<td>Required.<br /><br />
			This is the description of the view. It differs depending on what kind of view it is. See table below.
		</td>
	</tr>
	<tr>
		<td>Type</td>
		<td>Required.<br /><br />
			The type of view. Depends on what kind of view it is. See table below.
		</td>
	</tr>
	<tr>
		<td>Suffix</td>
		<td>Required.<br /><br />
			The type of element/workflow. This should be <i>View</i>.
		</td>
	</tr>
</table>

<br />
The following table describes the different view types.

<table>
	<tr>
    	<th style="width:40%";>View Type</th>
		<th>View Type Description</th>
		<th>View Description</th>
	</tr>
	<tr>
		<td><strong>State View</strong></td>
		<td>State</td>
		<td>Use the description part of the classID which the view is filterd on. Or in case it is scoped on a group, use the description part of the groupID.</td>
	</tr>
	<tr>
		<td><strong>Alert View</strong></td>
		<td>Alert</td>
		<td>Use the description part of the classID which the view is filterd on. Or in case it is scoped on a group, use the description part of the groupID.<br />
		<br />
		If the view is only scoped on Resolution state, use "ActiveAlerts" or something similar.
		</td>
	</tr>
	<tr>
		<td><strong>Performance View</strong></td>
		<td>Performance</td>
		<td></td>
	</tr>
	<tr>
		<td><strong>Event View</strong></td>
		<td>Event</td>
		<td
		</td>
	</tr>
</table>

<br />
Using the table above we get the following examples:

<table>
	<tr>
    	<th style="width:20%">View Type</th>
		<th style="width:40%">View Information</th>
		<th>View ID (MPID left out)</th>
	</tr>
	<tr>
		<td>State View</td>
		<td>Scoped on: Class<br />
			ClassID Description: IntegrationServiceLocalApplication</td>
		<td>MPID.IntegrationServiceLocalApplication.State.View</td>
	</tr>
	<tr>
		<td>State View</td>
		<td></td>
		<td></td>
	</tr>
	<tr>
		<td>Alert View</td>
		<td></td>
		<td></td>
	</tr>
	<tr>
		<td>Alert View</td>
		<td></td>
		<td></td>
	</tr>
	<tr>
		<td>Event View</td>
		<td></td>
		<td></td>
	</tr>
	<tr>
		<td>Performance View</td>
		<td></td>
		<td></td>
	</tr>
	<tr>
		<td>Performance View</td>
		<td></td>
		<td></td>
	</tr>
</table>
  
<br />
### Display name
The view display name is harder to set any fixed rules for. The view name is what is shown in the Operations Console and must be clear enought so that the operator knows whatÂ´s being show and to make it easy to navigate in the management pack.  
How to pick a name for the view may differ between mangement pack. The name for a view in a certain management pack may be absolutley clear but in another context doesnÂ´t make sense att all.
  
Based on the examples above the following display names coud be used.

<table>
	<tr>
    	<th>View ID (MPID left out)</th>
		<th>Display Name</th>
	</tr>
	<tr>
		<td>MPID.IntegrationServiceLocalApplication.State.View</td>
		<td>Integration Services</td>
	</tr>
</table>

<br />
---
<footer>
Version: 1.0<br />
Last updated: 2015-06-11 15:00:00<br />
</footer>
