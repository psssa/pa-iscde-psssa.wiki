Welcome to the pa-iscde-psssa wiki!

## METRICS PLUG-IN

My component is Metrics functionalities for PIDESCO.

When we run the component we will have three buttons that will generate the metrics:

**Metrics of the Project :** Will calculate the metrics of the workspace, and give the total and average of this metrics, "Number of Packages", "Number of Classes", "Number of Methods", "Number of Methods Override", "Number of Static Attributes", "Number of Attributes" and "Total Lines of Code".

**Metrics of the Class :** Will calculate the metrics of the selected class in the editor, in this case we can only see the total of the metrics that exist in that class which are, "Number of Methods", "Number of Methods Override", "Number of Static Attributes","Number of Attributes", "Total Lines of Code" and "Number of Parameters"

**Generate Metrics File :** This button will generate different .txt files, with the name of the workspace and the different classes that exists. This files will be stored in the workspace.

When someone extends my plug-in when pressed the Metrics of the Project the metrics that have been asked to add will appear in the end of the table generated. 

The same will happen to the class, but only if the class that is selected in the editor is the class that the user asked for.

My service will show and return a table with the metrics of the class requested, for that is necessary to give the full path of the class, the name of the class without the extension .java and the Composite where the table is going to be added.



