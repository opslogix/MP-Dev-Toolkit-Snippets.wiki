# Management Pack Content
## Folder naming


### Folder ID
The ID of the view is made up of three different parts, described below.  

![Application MPID](images/foldernaming.png "")  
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
			This is the description of the folder. This could be the management pack name och the a description of the views that will be contained in the folder. It's important that it's clear what the purpose of the folder is.
		</td>
	</tr>	
	<tr>
		<td>Suffix</td>
		<td>Required.<br /><br />
			The type of element/workflow. This should be <i>Folder</i>.
		</td>
	</tr>
</table>

<br />
Using the table above we get the following examples:

<table>
	<tr>
    	<th style="width:40%">Folder Information</th>
		<th>Folder ID (MPID left out)</th>
	</tr>
	<tr>
		<td>This folder is used to group all alert views in the management pack.</td>
		<td>MPID.AlertViews.Folder</td>
	</tr>
	<tr>
		<td>This folder is used to group all views related to a specific class, MPID.ApplicationServersCompuerRole.Class</td>
		<td>MPID.ApplicationServers.Folder</td>
	</tr>
</table>
  
<br />
### Display name
The folder display name is harder to set any fixed rules for. The folder name is what is shown in the Operations Console and must be clear enought so that the operator knows whatÂ´s being show and to make it easy to navigate in the management pack. Often itÂ´s a variation on the description part of the Folder ID.
  
Based on the examples above the following display names coud be used.

<table>
	<tr>
    	<th>Folder ID (MPID left out)</th>
		<th>Display Name</th>
	</tr>
	<tr>
		<td>MPID.AlertViews.Folder</td>
		<td>Alert views</td>
	</tr>
	<tr>
		<td>MPID.ApplicationServers.Folder</td>
		<td>Application Servers</td>
	</tr>
</table>

<br />
---
<footer>
Version: 1.0<br />
Last updated: 2015-06-11 15:00:00<br />
</footer>
