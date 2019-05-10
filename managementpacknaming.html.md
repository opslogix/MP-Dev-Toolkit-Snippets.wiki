# Management Pack Content
## Management pack naming

The following document describes the different rules affecting the name and ID of the management pack itself. The "Management Pack ID" (MPID) is the unique identifier of the management pack. The MPID must be the same as the filename and cannot contains any spaces or special characters.  
<br/>
The display name is what is shown in the Operations Console. It important that the MPID and display name makes it easy to identify the management pack.  

<br />
The different types of management packs have different naming conventions. Follow the links below to jump to the correct section.  

[Application management pack](#Application)  
[Extension management pack](#Extension)  
[Override management pack](#Override)  
[Service management pack](#Service)    

---
### <a name="Application"></a>Application management pack
#### MPID 
The MPID of a Application management pack is made up of the following parts.

![Application MPID](images/mpnaming.application.png "")  
The different parts are separated with dots. 

<table>
	<tr>
    	<th style="width:35%";>Part</th>
		<th>Description</th>
	</tr>
	<tr>
		<td style="text-align:top">Prefix</td>
		<td>Required. <br /><br />
			The prefix is used to distinguish management packs created in-house and should be the same for all management packs.
		</td>
	</tr>
	<tr>
		<td>Application name</td>
		<td>Required.<br /><br />
			The name of the application. Hyphens (-), dots (.) and spaces should be removed.
		</td>
	</tr>
	<tr>
		<td>Application version</td>
		<td>Required.<br /><br />
			The version of the application. This is needed if management packs for different versions of the application are to be able to coexist in the management group.
		</td>
	</tr>
</table>

<br />  
Below are some examples of Management pack IDs.

<table>
	<tr>
    	<th style="width:35%";>Application info</th>
		<th>MPID</th>
	</tr>
	<tr>
		<td style="text-align:top">
			<strong>Prefix:</strong> MyCompany.  <br />
			<strong>Application name:</strong> Enterprise Alert. <br />  
			<strong>Application version:</strong> 2015.
		</td>
		<td>MyCompany.EnterpriseAlert.2015
		</td>
	</tr>
	<tr>
		<td style="text-align:top">
			<strong>Prefix:</strong> MyCompany.  <br />
			<strong>Application name:</strong> Snippet Test. <br />  
			<strong>Application version:</strong> 1.0.
		</td>
		<td>MyCompany.SnippetTest.1.0
		</td>
	</tr>
</table>


#### Display Name
The display name of a Application management pack is almost the same as the MPID but "cleaned up". It contains the following parts:

![Application MPID](images/mpnaming.application.png "")  
The different parts are the same as for the MPID (see above) and are separated with spaces.  
Below are some examples of Management pack display names.

<table>
	<tr>
    	<th style="width:50%";>MPID</th>
		<th>Display Name</th>
	</tr>
	<tr>
		<td style="text-align:top">
			MyCompany.EnterpriseAlert.2015
		</td>
		<td>
			MyCompany Enterprise Alert 2015
		</td>
	</tr>
	<tr>
		<td style="text-align:top">
			MyCompany.SnippetTest.1.0<br />			
		</td>
		<td>MyCompany SnippetTest 1.0
		</td>
	</tr>
</table>
<br />
---
### <a name="Extension"></a>Extension management pack
#### MPID 
The MPID of a Extension management pack is made up of the following parts.

![Application MPID](images/mpnaming.extension.png "")  
The different parts are separated with dots. 

<table>
	<tr>
    	<th style="width:35%";>Part</th>
		<th>Description</th>
	</tr>
	<tr>
		<td style="text-align:top">Prefix</td>
		<td>Required. <br /><br />
			The prefix is used to distinguish management packs created in-house and should be the same for all management packs.
		</td>
	</tr>
	<tr>
		<td>Affected MP ID</td>
		<td>Required.<br /><br />
			This is the MPID of the management pack which is affected by the Extension Management Pack. So if we were to create a management pack to extend the SQL Server monitoring the MPID of the SQL Server Management Pack would be used. 

		</td>
	</tr>
	<tr>
		<td>Suffix</td>
		<td>Required.<br /><br />
			The suffix is used to mark this management pack as an â€œExtension Management Packâ€.
			The suffix should be â€œExtensionâ€.
		</td>
	</tr>
</table>


<br />  
Below are some examples of Management pack IDs.

<table>
	<tr>
    	<th style="width:35%";>Affected MPID</th>
		<th>MPID</th>
	</tr>
	<tr>
		<td style="text-align:top">
			<strong>Prefix:</strong> MyCompany.  <br />
			<strong>Affected MPID:</strong> Microsoft.Windows.Server.2008.Discovery <br />
		</td>
		<td>MyCompany.Microsoft.Windows.Server.2008.Discovery.Extension</td>
	</tr>
	<tr>
		<td style="text-align:top">
			<strong>Prefix:</strong> MyCompany.  <br />
			<strong>Affected MPID:</strong> Microsoft.SQLServer.2012.Monitoring <br />	
			
		</td>
		<td>MyCompany.Microsoft.SQLServer.2012.Monitoring.Extension</td>
	</tr>
</table>


#### Display Name
The display name of a Extension management pack is almost the same as the MPID. It contains the following parts:

![Application MPID](images/mpnaming.extension.displayname.png "")  
The different parts are the same as for the MPID (see above) with one difference. Instead of using the affected MPID you use the display name. The parts are separated with spaces.  

<br />
Below are some examples of Management pack display names.

<table>
	<tr>
    	<th style="width:35%";>Affected MP Display Name</th>
		<th>Display Name</th>
	</tr>
	<tr>
		<td style="text-align:top">
			<strong>Prefix:</strong> MyCompany.  <br />
			<strong>Affected MP Display Name:</strong> SQL Server 2012 (Monitoring) <br />	
		</td>
		<td>MyCompany SQL Server 2012 (Monitoring) Extension</td>
	</tr>
	<tr>
		<td style="text-align:top">
			<strong>Prefix:</strong> MyCompany.  <br />
			<strong>Affected MPDisplay Name:</strong> Windows Server 2008 Operating System (Discovery) <br />	
		</td>
		<td>MyCompany Windows Server 2008 Operating System (Discovery) Extension</td>
	</tr>
</table>
<br />
---
### <a name="Override"></a>Override management pack
#### MPID
The MPID of an Overrides Management Pack differs some from the other management pack types. It is composed of the following parts.

![Application MPID](images/mpnaming.overrides.png "")  
The different parts are separated with dots.  

<table>
	<tr>
    	<th style="width:35%";>Part</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>Affected MP ID</td>
		<td>Required.<br /><br />
			This is the MPID of the management pack which is affected by the Override Management Pack. So if we were to create a management pack to tune the SQL Server monitoring the MPID of the SQL Server Management Pack would be used.
		</td>
	</tr>
	<tr>
		<td>Suffix</td>
		<td>Required.<br /><br />
			The suffix is used to mark this management pack as an â€œOverride Management Packâ€.
			The suffix should be â€œOverridesâ€.
		</td>
	</tr>
</table>

<br />  
Below are some examples of Management pack IDs.

<table>
	<tr>
    	<th style="width:35%";>Affected MPID</th>
		<th>MPID</th>
	</tr>
	<tr>
		<td style="text-align:top">
			<strong>Affected MPID:</strong> Microsoft.Windows.Server.2008.Discovery <br />
		</td>
		<td>Microsoft.Windows.Server.2008.Discovery.Overrides</td>
	</tr>
	<tr>
		<td style="text-align:top">
			<strong>Affected MPID:</strong> Microsoft.SQLServer.2012.Monitoring <br />	
		</td>
		<td>Microsoft.SQLServer.2012.Monitoring.Overrides</td>
	</tr>
</table>
  
#### Display Name
The Display Name of an Overrides Management Pack is composed of the following parts.  

![Application MPID](images/mpnaming.overrides.displayname.png "")  
The different parts are separated with spaces.  

<br />
Below are some examples of Management pack display names.

<table>
	<tr>
    	<th style="width:35%";>Affected MP Display Name</th>
		<th>Display Name</th>
	</tr>
	<tr>
		<td style="text-align:top">
			<strong>Affected MP Display Name:</strong> SQL Server 2012 (Monitoring) <br />	
		</td>
		<td>SQL Server 2012 (Monitoring) Overrides</td>
	</tr>
	<tr>
		<td style="text-align:top">
			<strong>Affected MPDisplay Name:</strong> Windows Server 2008 Operating System (Discovery) <br />	
		</td>
		<td>Windows Server 2008 Operating System (Discovery) Overrides</td>
	</tr>
</table>
<br />
---
### <a name="Service"></a>Service management pack
#### MPID
The MPID of a Service Management Pack is composed of the following parts.

![Application MPID](images/mpnaming.service.png "")  
The different parts are separeted with dots.


<table>
	<tr>
    	<th style="width:35%";>Part</th>
		<th>Description</th>
	</tr>
	<tr>
		<td style="text-align:top">Prefix</td>
		<td>Required. <br /><br />
			The prefix is used to distinguish management packs created in-house and should be the same for all management packs.
		</td>
	</tr>
	<tr>
		<td>Service name</td>
		<td>Required.<br /><br />
			The name of the service. Hyphens (-), dots (.) and spaces should be removed.
		</td>
	</tr>
	<tr>
		<td>Service version</td>
		<td>Required.<br /><br />
			The version (Major.Minor) of the service.
			If no clear version of the service exist, use an arbitrary version. This is needed if management packs for different versions of the service are to be able to coexist in the management group.
		</td>
	</tr>
</table>

<br />  
Below are some examples of Management pack IDs.

<table>
	<tr>
    	<th style="width:35%";>Service info</th>
		<th>MPID</th>
	</tr>
	<tr>
		<td style="text-align:top">
			<strong>Prefix:</strong> MyCompany.  <br />
			<strong>Service name:</strong> Epost<br />  
			<strong>Service version:</strong> N/A
		</td>
		<td>MyCompany.Epost.1.0
		</td>
	</tr>
	<tr>
		<td style="text-align:top">
			<strong>Prefix:</strong> MyCompany.  <br />
			<strong>Service name:</strong> On-Call Management <br />  
			<strong>Service version:</strong> 2.0
		</td>
		<td>MyCompany.OnCallManagement.2.0
		</td>
	</tr>
</table>

#### Display Name
The Display Name of a Service Management Pack is composed of the following parts.

![Application MPID](images/mpnaming.service.png "")  
The different parts are separeted with spaces.
  
<br />
Below are some examples of Management pack display names.

<table>
	<tr>
    	<th style="width:35%";>Affected MP Display Name</th>
		<th>Display Name</th>
	</tr>
	<tr>
		<td style="text-align:top">
			<strong>Affected MP Display Name:</strong> SQL Server 2012 (Monitoring) <br />	
		</td>
		<td>SQL Server 2012 (Monitoring) Overrides</td>
	</tr>
	<tr>
		<td style="text-align:top">
			<strong>Affected MPDisplay Name:</strong> Windows Server 2008 Operating System (Discovery) <br />	
		</td>
		<td>Windows Server 2008 Operating System (Discovery) Overrides</td>
	</tr>
</table>
<br />

Below are som examples of Display names.

<table>
	<tr>
    	<th style="width:50%";>MPID</th>
		<th>Display Name</th>
	</tr>
	<tr>
		<td style="text-align:top">
			MyCompany.Epost.1.0
		</td>
		<td>
			MyCompany Epost 1.0
		</td>
	</tr>
	<tr>
		<td style="text-align:top">
			MyCompany.SnippetTest.1.0<br />			
		</td>
		<td>MyCompany On-Call Management 2.0</td>
	</tr>
</table>
<br />
---

<footer>
Version: 1.0<br />
Last updated: 2015-06-11 15:00:00<br />
</footer>
