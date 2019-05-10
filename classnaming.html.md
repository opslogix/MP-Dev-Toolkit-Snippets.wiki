# Management Pack Content
## Class naming
A class element can be created in either an application, service or extension management pack, based on the requirements for that management pack. The ID and name is not affected by the type of management pack.

### Class ID
The ID of the class is made up of three different parts, described below.  

![Application MPID](images/classnaming.png "")  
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
			This is a description of the class. Itâ€™s hard to give any definitive guidelines on how descriptive it should be but it should be easy to understand what the class is representing. <strong>If possible, it should contain the base class</strong>.<br />
			Since the class ID cant contain any spaces they must be removed.<br />
			<br />
			The most common base classes are the following:
			<table>
				<tr><th>Base Class</th><th>Add to desciption</th></tr>
				<tr><td>Computer Role</td><td>ComputerRole</td></tr>
				<tr><td>Local Application</td><td>LocalApplication</td></tr>
				<tr><td>Application Component</td><td>ApplicationComponent</td></tr>
				<tr><td>Network Node</td><td>NetworkNode</td></tr>
				<tr><td>Computer Grouo</td><td>Group</td></tr>
				<tr><td>Instance Grouo</td><td>Group</td></tr>
			</table>
			<br />
			This is used alot when auhtoring with the MP Authoring Snippets. When a reference is made to the <em>description part</em> of the class id this is what it means.
		</td>
	</tr>
	<tr>
		<td>Type</td>
		<td>Required.<br /><br />
			The type of element/workflow. This should be <i>Class</i>.
		</td>
	</tr>
</table>

Below are some examples of class IDs.  

<table>
	<tr>
    	<th style="width:40%";>Application info</th>
		<th>MPID</th>
	</tr>
	<tr>
		<td style="text-align:top">
			<strong>MPID:</strong> MyCompany.TestMP.3.0  <br />
			<strong>Class description:</strong> Application Server<br />
			<strong>Base class:</strong> Computer Role<br />
		</td>
		<td>MyCompany.TestMP.3.0.ApplicationServerComputerRole.Class</td>
	</tr>
	<tr>
		<td style="text-align:top">
			<strong>MPID:</strong> MyCompany.TestMP.3.0  <br />
			<strong>Class description:</strong> Integration Service<br />
			<strong>Base class:</strong> Local Application<br />
		</td>
		<td>MyCompany.TestMP.3.0.IntgrationServiceLocalApplication.Class</td>
	</tr>
	<tr>
		<td style="text-align:top">
			<strong>MPID:</strong> MyCompany.TestMP.3.0  <br />
			<strong>Class description:</strong> Temperature Sensor<br />
			<strong>Base class:</strong> Network Node<br />
		</td>
		<td>MyCompany.TestMP.3.0.TemperatureSensorNetworkNode.Class</td>
	</tr>
	<tr>
		<td style="text-align:top">
			<strong>MPID:</strong> MyCompany.TestMP.3.0  <br />
			<strong>Class description:</strong> Adonis Applicance<br />
			<strong>Base class:</strong> Network Node<br />
		</td>
		<td>MyCompany.TestMP.3.0.AdonisApplicanceNetworkNode.Class</td>
	</tr>
</table>

<br />
### Display name
The display name should be chosen to that itâ€™s easy to understand what class it is. Itâ€™s not as tightly controlled as the Class ID but should still follow the same basic principal. Itâ€™s important that you understand what the class is representing without making the name to complicated. Include the base class if it makes the name clearer, but it's not mandatory.

Based on the example above the display name could be:

    TestMP Application Server Computer Role  
    MyCompany TestMP Integration Service Local Application
    Temperature Sensor Network Node
    Adonis Applicance

<br />
---
<footer>
Version: 1.0<br />
Last updated: 2015-06-11 15:00:00<br />
</footer>
