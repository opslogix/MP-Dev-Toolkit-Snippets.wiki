# MP Authoring Snippets Guides
## New Class, ComputerRole
>**Before you begin:** Before creating a new class you need to decide on a class ID and a display name. You should also think about if your class should have any properties.
>  
>For more information, consult the *Management Pack Content* document, section *Workflow/Element naming*.  
>
>[Class naming](classnaming.html "")  
    
<br />    
If the project is not open in Visual Studio, open it.  

<br />
Right-click the project name in the solution explorer and choose `Add\New folder`. The name of the folder should be same as the description part of the Class ID. So if the full Class ID is `MyCompany.TestMP.3.0.ApplicationServerComputerRole.Class`, the folder would be named `ApplicationServerComputerRole`.
  
<br />  

![AddNewItem](https://user-images.githubusercontent.com/18646392/57522560-1da65380-7323-11e9-8500-05baead9c97b.png)
<br /> 
Right-click the new folder and choose `Add\New Item...`.  
In the list, select `Empty Management Pack Fragment`.  

<br />  

![Class ComputerRole FragmentName](https://user-images.githubusercontent.com/18646392/57522583-2008ad80-7323-11e9-9ac6-fc815c749070.png)
<br />
Enter a name for the fragment. This should be the same as the folder you created before. Click `Add`. The fragment is created and opened.
  
<br />

![Class ComputerRole Snippets](https://user-images.githubusercontent.com/18646392/57522585-2008ad80-7323-11e9-8d80-2fed98491bbd.png)
<br />
Right-click between the `<ManagementPackFragment>` tags and select `Insert
snippet`. Choose `MPAuthoring\Classes\Computer Role`. Depending on how many properties the class should have, choose the corresponding Computer Role snippet. The code is inserted.
  
<br />  

![Class ComputerRole MPID](https://user-images.githubusercontent.com/18646392/57522584-2008ad80-7323-11e9-982f-658964dd8a36.png)
<br /> 
Enter the MPID and press `tab`.  
Enter the class name. This is the description part of the class ID and should be the same as the fragement name.
 
Press `tab`.

<br />
*If you have choosen a snippet for a class with one or more properties, do the following 
step for each property. Otherwise, skip this step and continue with Class Display Name.*
  
![Class PropertyName](https://user-images.githubusercontent.com/18646392/57522601-21d27100-7323-11e9-9e2d-4f53d71b4e83.png)
<br /> 
Enter the name of the property and press `tab`. Choose a type for the property. If it is a string, just press `tab`. Otherwise, press `Backspace` and then press `Ctrl-Space`. A list of possible types are shown. Pick one and press `enter`. Press `tab`. 
*Repeat this for each property.*
  
<br />

![Class DisplayName](https://user-images.githubusercontent.com/18646392/57522587-20a14400-7323-11e9-819e-2a8fe7daa2cc.png)
<br />
Enter the Class display name you decided on earlier. The class description is automatically generated from the display name. Press `tab`.

	

<br />
*If you have choosen a snippet for a class with one or more properties, do the following 
step for each property. Otherwise, skip this and continue to the last step.*

![Class PropertyDescription](https://user-images.githubusercontent.com/18646392/57522600-21d27100-7323-11e9-98b9-baaa3cccb493.png)
<br />
The property name is automatically entered as display name. But enter a short description of the property and press `tab`. *Repeat this for each property*.
   
<br />
Press `enter` to stop editing the snippet. The class has now been created.  
Save the file/project.
<br />
<footer>
Version: 1.0<br />
Last updated: 2015-06-11 15:00:00<br />
</footer>
