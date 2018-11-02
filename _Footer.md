Step 1:
Get your points in via an object merge or scattering points on something.

Step 2:
Copy to points with packed inputs turned on you can copy anything even a default sphere will do as only points will be exported.

Step 3:
Create a point wrangle and paste the code from the github file pointWrangle_composeOtoyMatrix

Step 4:
Create an HDA(Houdini digital asset) by creating a subnet and naming it whatever you want. Right click it and create digital asset to make it an HDA.

Step 5:
Go in type properties and drag and drop a button into existing parameters name the label to be whatever you like and in the Callback Script of the button paste the code from he git hub file Callback_Script_forTheButton

Step 6:
In the scripts tab of the type properties go to the event handler drop-down menu and select Python Module. You will notice there is a new Script Pythonmodule* createdfor you in the above sripts area. So you will need to paste the code from HDA_ScriptTab_PythonModule
