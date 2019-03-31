## The Diaitica Node

Diatica is implemented into DialogOS as a plugin. Therefore the Code for the Daitica Node extends the built-in Node for DialogOS. //
The node takes to arguments from the variables. These variables are needed to send the server requests to the habitica website. The class has the following methods: <br />
`getSlot` - This method gets value of the variables.
`execute` - When the node is executed in DialogOS this Method gets called. It gets the values for the different user credentials. Afterwards, it opens an HTTP connection to the server and sends the appropriate request in regard to the `"eingabe"` variable, in which the kind of request is saved.
<br />The request can be kind of `"hp"`, `"sleep"`, `"wake_up"`, `"exp"`, `"all_due_tasks"`, `"spec_task"`, `"add_tags"`, `"get_taglist"`.
- `hp`: based on the user credentials returns the current health
- `sleep`: if the user is already asleep the program will notify him, otherwise it set the character asleep
- `wake_up`: this works analogously to sleep but with waking up
- `exp`: based on the user credentials returns the current experience points
- `all_due_tasks`: returns the due tasks of the user
- `spec_task`: returns a specific task based on previously specified constraint
- `add_tags`: add three tags "1h", "30min", "15min" to the account
- `get_taglist`: returns all tags, which are needed for the tasks requests and the add_tags request
 
The `createEditorComponent method creates the textboxes for the user credentials.
## The HTTP Connection
This class enables the request to the website. The class has two different modes depending on the setting of the request. If the request contains "get" then the URL is checked and regards to that the response gets evaluated and returns a response.
Analogously the "send" request is evaluated and a response is formulated.  

## The Grammar
Our grammar offers a variety of different sentences and expressions that the dialogue system can comprehend and evaluate. The dynamic grammar offers a flexible way to implement new expressions and gives a nice framework to store information inside the variables, for example when asking for a specific task. These variables are then evaluated inside the plugin.
 
## Technical issues

While working on the add on of Habitica for DialogOS we encountered the issue which programming language we should use. At first, we focused on using Python, as this is the language in which we are the most proficient. But as we decided to implement our Habitica idea as a plugin and not as a client we realized that Java would provide fewer difficulties for us. As the main program, DialogOS, is programmed in Java, pure programming in Python wouldn't be possible and thus we would have needed to work with Jython. However, as we heard from the other teams which kind of difficulties they have faced while using it (little library support, bugs, ...) we thought that with Java we could have a little less stress as we than could avoid these conflicts.
