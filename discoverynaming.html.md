# Management Pack Content
## Discovery naming
A discovery is tightly coupled with either a class/relationship or a group and the name and ID of the discovery will reflect the object being discovered. 

### Discovery ID
The ID of the disocvery is made up of three different parts, described below.

![Application MPID](images/discoverynaming.png "")  
The different parts are separated with dots.

<table>
	<tr>
    	<th style="width:35%";>Part</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>MPID</td>
		<td>Required. <br /><br />
			This is the management pack ID. This must be included to make the group ID unique in the management group. To learn more about MPID, see <a href="managementpacknaming.html">Management pack naming</a>
		</td>
	</tr>
	<tr>
		<td>Class Description</td>
		<td>Required.<br /><br />
			This should be the same as the description of the class being discovered. 
		</td>
	</tr>
	<tr>
		<td>Type</td>
		<td>Required.<br /><br />
			The type of element/workflow. This should be <em>Discovery</em>.
		</td>
	</tr>
</table>

Below are some examples of discovery IDs.  

<table>
	<tr>
    	<th style="width:40%">Group info</th>
		<th>MPID</th>
	</tr>
	<tr>
		<td><strong>MPID:</strong> MyCompany.TestMP.3.0<br />
			<strong>Class description:</strong> ApplicationServerComputerRole<br />
		</td>
		<td>MyCompany.TestMP.3.0.ApplicationServerComputerRole.Discovery</td>
	</tr>
	<tr>
		<td style="text-align:top">
			<strong>MPID:</strong> MyCompany.TestMP.3.0  <br />
			<strong>Group description:</strong> IntegrationServiceApplicationComponent<br />
		</td>
		<td>MyCompany.TestMP.3.0.IntegrationServiceApplicationComponent.Discovery</td>
	</tr>
</table>

<br />
### Display name
The group display name is made of the following parts.  
![Application MPID](images/discoverynaming.displayname.png "")  
The different parts are separated with spaces.

<table>
	<tr>
    	<th style="width:35%";>Part</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>Prefix</td>
		<td>Required. <br /><br />
			The prefix should be â€œDiscoversâ€ for most cases. This is used when a class or relationship is being discovered.<br />
			<br />
			When a discovery is used to populate a group the word â€œPopulatesâ€ is used instead.
		</td>
	</tr>
	<tr>
		<td>Class display name</td>
		<td>Required.<br /><br />
			This is the display name or the description from the id of the class, relationship or group that it being discovered/populated.
		</td>
	</tr>
</table>

<br />
Based on the example above the display name could be the following.
The first two examples uses the display name, the last example uses the description part of the class ID.

	Populates Application Servers Group
	Discovevrs Application Server

	Discovers IntegrationServiceApplicationComponent

<br />
---
<footer>
Version: 1.0<br />
Last updated: 2015-06-11 15:00:00<br />
</footer>
