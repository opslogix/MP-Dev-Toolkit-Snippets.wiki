# Management Pack Content
## Group naming
The naming of a group is a bit trickier since a group can be used for a lot of different things. A group is basically just a type of class. But since they are used a bit differently the naming differs from the class type.

### Group ID
The ID of the group is made up of three different parts, described below.

![Application MPID](images/groupnaming.png "")  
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
		<td>Description</td>
		<td>Required.<br /><br />
			This is a description of the group. Itâ€™s hard to give any definitive guidelines on how descriptive it should be but it should be easy to understand what the group is used for. The description should end with <em>Group</em>. 
		</td>
	</tr>
	<tr>
		<td>Type</td>
		<td>Required.<br /><br />
			The type of element/workflow. This should be <em>Class</em>.
		</td>
	</tr>
</table>


Below are some examples of group IDs.

<table>
	<tr>
    	<th style="width:40%";>Group info</th>
		<th>MPID</th>
	</tr>
	<tr>
		<td style="text-align:top">
			<strong>MPID:</strong> MyCompany.TestMP.3.0  <br />
			<strong>Group description:</strong> Application Servers<br />			
		</td>
		<td>MyCompany.TestMP.3.0.ApplicationServerGroup.Class</td>
	</tr>
	<tr>
		<td style="text-align:top">
			<strong>MPID:</strong> MyCompany.TestMP.3.0  <br />
			<strong>Group description:</strong> Servers Without Indexing Service<br />			
		</td>
		<td>MyCompany.TestMP.3.0.ServersWithoutIndexingServiceGroup.Class</td>
	</tr>
</table>

<br />
### Display name
The group display name is made of the following parts.  
![Application MPID](images/groupnaming.displayname.png "")  
The different parts are separated with spaces.

<table>
	<tr>
    	<th style="width:35%";>Part</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>Prefix</td>
		<td>Required. <br /><br />
			This is used to easily filter the groups created in-house and should be the same for all groups.
		</td>
	</tr>
	<tr>
		<td>Description</td>
		<td>Required.<br /><br />
			This is a description of the group. Itâ€™s hard to give any definitive guidelines on how descriptive it should be but it should be easy to understand what the group is used for.
		</td>
	</tr>
	<tr>
		<td>Suffix</td>
		<td>Required.<br /><br />
			This should be <em>Group</em>.
		</td>
	</tr>
</table>

<br />
Based on the example above the display name could be:

	MyCompany Application Servers Group
	MyCompany Servers Without Indexing Service Group

<br />
---
<footer>
Version: 1.0<br />
Last updated: 2015-06-11 15:00:00<br />
</footer>
