```notes: need to add new line when using ##### herder```

##Developer’s Guide
###1 - Introduction
CalenDear is a desktop based task management tool built using Java.

This guide hopes to bring you up to speed as a collaborator by a top-down approach. Let us first have a brief overview on CalenDear’s architecture before diving deeper into each component’s implementation.
###2 - Architecture

 

Figure 1: Architecture Diagram for CalenDear

The architecture diagram of CalenDear above provides you with a top-down view of the components that makes up the application.

* UI Component: The UI component reads user inputs and renders formatted string output. 
* Logic: The main logic of the application. It contains code to parse raw user input into Task object as well as handle all the user input after parsing.
* Storage: Deals with all IO requirements of CalenDear such as file IO for writing to the text file database and network IO to make calls to Google API for Google Calendar synchronization.
* Util: Contains all utility functions and objects that will be used throughout the application such as Task object.
###3 - UI Component

####3.1 - Purpose
UI component reads users’ commands and display the feedbacks to the user through a command line interface.

####3.2 - User Interaction

 
Figure 2: Sequence Diagram for UI

This sequence diagram shows the general use case of the UI Component: 

1.	Controller reads in the command as raw string input.
2.	Controller passes the input to the Logic component.
3.	Controller receives an ArrayList of Task objects requested by or added from Logic component.
4.	Controller passes ArrayList of Task objects to View 
5.	View displays the tasks.
 

####3.3 - Class Breakdown
 
Figure 3: Class Diagram for UI

####3.4 - Controller Class
Controller composes a View class and a CDLogic class. It uses Scanner to read raw user input, calls CDLogic to parse the data and renders the GUI using View.

####3.5 - View Class
View class contains different display functions to be called by Controller. Each display function corresponds to one Command type. The following examples are the two display functions for Add and Search Command.  


#####3.5.1 - Notable APIs

Return Type	Method	Purpose
void	DisplayAdd(Task task)	Print the task added
void	DisplaySearch(ArrayList<Tasks> tasks)	Print the search results


 
###4 - Logic Component

####4.1 - Purpose
The Logic Component is the backbone of the application. It parses user inputs and handles the state of data within the application. 

####4.2 - Class Breakdown
 
Figure 4: Class Diagram for Logic


The class diagram above shows how the Logic Component is structured. CDLogic is a façade class that makes straight calls to Parser and Action classes. 
 
####4.3 - User Interaction
 
Figure 5: Sequence Diagram for Logic

Logic Component is called during initialization and when parsing and executing user commands. The sequence diagram above delineates the flow of execution during the two events:

During Initialization:

1.	UI instantiates a CDLogic object.
2.	CDLogic instantiates an Action object.
3.	Action creates a DataManager object to load data from Storage.

During Loop:

1.	CDLogic receives user input from the UI
2.	CDLogic sends the user input to Parser
3.	Parser makes sense of the input and returns a Command object to CDLogic
4.	CDLogic passes the Command object to Action
5.	Action reads and executes the Command object
6.	Action sends the new information to DataManager
7.	Action returns feedback to CDLogic
8.	CDLogic sends the feedback to UI to be displayed

####4.4 - Parser Class
Parser uses regex to match and parse user input. It composes of DateParser that helps to parse date information. Let us consider what happens when a user attempts to update a task. The command format for the user is:

update <taskID> <flag and parameter pairs>

The code below shows how Parser crunches the information:

private static final String PATTERN_UPDATE_BY_INDEX = 
"(\\bupdate\\b) +(\\d+) +"					//represent the groups update and <taskID>
+ "(?:(?:(\\b" + NAME + "\\b) *"+ NEGATIVE_LOOKAHEAD_KEYWORDS +") *"//represent the groups name and <newName>
+ "|(?:(\\b" + BY + "\\b) *"+ NEGATIVE_LOOKAHEAD_KEYWORDS +") *"//represent the groups by and <dateAndTime>
+ "|(?:(\\b" + FROM + "\\b) *"+ NEGATIVE_LOOKAHEAD_KEYWORDS +") *"//represent the groups from and <dateAndTime>
+ "|(?:(\\b" + TO + "\\b) *"+ NEGATIVE_LOOKAHEAD_KEYWORDS +") *"//represent the groups to and <dateAndTime>
+ "|(?:(\\b" + FLOAT + "\\b) *()) *"			//represent the group float	
+ "|(?:(\\b"+ AT + "\\b) *"+ NEGATIVE_LOOKAHEAD_KEYWORDS +") *"//represent the groups at and <newLocation>
+ "|(?:(\\b"+ NOTE + "\\b) *"+ NEGATIVE_LOOKAHEAD_KEYWORDS +") *"//represent the groups note and <newNote>
+ "|(?:(\\b" + TAG + "\\b) *"+ NEGATIVE_LOOKAHEAD_KEYWORDS +") *"//represent the groups tag and <newTag>
+ "|(?:(\\b" + IMPORTANT + "\\b) *()) *"			//represent the group important
+ "|(?:(\\b"+ DONE + "\\b) *()) *)+";			//represent the group done


PATTERN_UPDATE_BY_INDEX string will be used to match and capture the necessary flags and parameters. With the necessary parameters, Parser will then make a call to DateParser to process date information from user input.


#####4.4.1 - Notable APIs

Return Type	Method	Purpose
Command	parse(String rawInput)	Convert raw input string into a Command object with all the necessary arguments.
 

####4.5 - DateParser Class
DateParser reads and parses literal date strings as well as smart dates such as “Next Friday” or “Tomorrow”. It employs a third party library PrettyTime that interprets smart dates.

####4.6 - Action Class
Action maintains three data structures to manage the state of the application when instantiated. 

1.	ArrayList<Task> _data stores the tasks that are added to CalenDear. 
2.	Stack<Command> _undoStack keeps all the commands that have been executed.
3.	Stack<Command> _redoStack maintain a stack of all the commands that has been undone, so that the undo Commands can be re-executed. This stack will be cleared every time a command that is not undo is executed.

All public methods of Action will take in a Command object and execute based on the type of command. Action extracts information in different Command objects and mutate the state of  _data accordingly. _undoStack and _redoStack contains the information to store the undone or redone Task object and place it back to the _data ArrayList.

#####4.6.1 - Notable APIs

Return Type	Method	Purpose
Task	exeAdd(CommandAdd c)	Adds a new Task, returns the Task that has been added.
Task	exeDelete(CommandDelete c)	Deletes an already existing Task, returns the Task that has been deleted.
ArrayList<Task>	exeDisplay(CommandDisplay c)	Returns the array list of tasks that has to be displayed.

###5 - Storage Component

####5.1 - Purpose
In order to simplify CalenDear’s application logic, the Storage Component provides an abstraction for all IO management. This helps Logic Component to handle network and file exceptions when connecting to Google or writing user tasks to databases. Let us take a deeper look into Storage Component to understand how it achieves that.

####5.2 - User Interaction
 

Figure 6: Sequence Diagram for Storage

This sequence diagram shows the two most common use case of the Storage Component: 

1.	Storing tasks to database
When storing new tasks, Logic Component will pass DataManager an ArrayList of Tasks objects. DataManager will then pass these Tasks to FileIO class that handles the writing into the database. 

2.	Synchronizing a task with Google Calendar
If the user has been authenticated to Google, Logic Component will call DataManager to add a user task to Google. DataManager will then direct the Task to GoogleIO which contains the necessary Google Java API to make the synchronization.

#####5.3 - DataManager Class
The DataManager class acts as a Facade class for the Logic Component to reduce the dependencies with multiple other Storage Component classes. As a result, DataManager contains repeated public functions of FileIO and GoogleIO which we will explore in detail later.

#####5.3.1 - Notable APIs

Return Type	Method	Purpose
void	insertDataToFile(ArrayList<Tasks> tasks)	Write session data to database.
ArrayList<Tasks>	getDataFromFile()	Get database tasks.
void	loginGoogle()	Authenticate with google
String eventId	addTaskToGoogle(Task task)	Add a task to google.
 
####5.4 - FileIO Class
FileIO reads and writes data to a database. When instantiated with a filename, it looks for the file using the directory specified and creates it if the file does not exist
 
####5.5 - GoogleIO Class
GoogleIO class is a wrapper around Google’s Java Client API library that make HTTP calls to Google’s server in order to synchronize Tasks to Google Calendar.  

During login, we obtain the user’s credentials by calling authorize(). With the user credentials, the DataManager class can now call the following public methods in the table below.

#####5.5.1 - Notable APIs

Return Type	Method	Purpose
void	login()	Obtain user credentials
int eventId	addEvent(Task task)	Adds Task to Google
void	deleteEvent(Task task)	Deletes Task from Google


Both methods addTask(Task task) and deleteTask(Task task) will call Google API with the required user credentials to synchronise.

          

 
##6 - Looking Ahead

We believe that great software can never be completely done and there are many more things that you can help achieve as a collaborator! 
###6.1 – GUI
During the early development phase of CalenDear, Google Calendar integration has been our key focus as it helps us to attract users more quickly. However, we recognise that CalenDear can be improved aesthetically to appeal to an even larger target audience. 

###6.2 - Real Time Alerts
CalenDear currently reminds users their most pressing tasks on demand. However, we believe that CalenDear can start to become more like an personal assistant by being more pro-active and reminding the user automatically that the deadline is reaching as long as the application is kept alive.








 
##Credits

Development of CalenDear would definitely not been as smooth and quick without the help of third party open-sourced library. The CalenDear team would like to thank the contributors of the following library:

* Natty: A Java smart date parser


