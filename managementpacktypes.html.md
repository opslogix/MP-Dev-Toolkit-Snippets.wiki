# Management Pack Content
## Management pack types

This document describes the different types of management packs. There isnÂ´t any real difference between them but this separation makes it easier to manage and author them. The table below describes the different types.


<table>
	<tr>
    	<th style="width:35%";>Management pack type</th>
		<th>Comment</th>
	</tr>
	<tr>
		<td style="text-align:top">Application management pack</td>
		<td>This type of management pack contains monitoring for a specific application. It 	could be a third party management pack, e.g. Exchange MP by Microsoft. Or a 	management pack developed in house. <br /><br />But itÂ´s only contains monitoring for the 	application, not the service.</td>
	</tr>
	<tr>
		<td>Extension management pack</td>
		<td>An â€œExtension Management Packâ€ contains extensions to an â€œApplication Management 	Packâ€. It could be more detailed monitoring (more monitors/rules) or bug fixes/	improvements to already existing workflows.<br /><br />
			Itâ€™s important to note that overrides should not be saved in this type of management pack, unless they are directly linked to one of the workflows in the management pack.</td>
	</tr>
	<tr>
		<td>Overrides management pack</td>
		<td>In this type of management pack overrides and the groups used for the overrides are 	saved.</td>
	</tr>
	<tr>
		<td>Service management pack</td>
		<td>A â€œService Management Packâ€ is used to build the monitoring of a service. This 	includes Distributed Applications, Service level objects, views and groups related 	to the service.</td>
	</tr>
</table>

<br />
The type of management pack controls how it should be named and is discussed more in [Management pack naming](managementpacknaming.html "Management pack naming"). It also controls which type of workflows are mandatory and which should not exist in the management pack. This is described in [Management pack content](managementpackcontent.html "Managemetn pack content"). 



<footer>
Version: 1.0<br />
Last updated: 2015-06-11 15:00:00<br />
</footer>
