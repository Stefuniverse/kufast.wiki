# Welcome to the kufast Wiki!
This page serves a landing page for this project. The wiki is structured in three major parts, which can be found below.

### Tool Documentation
The full documentation of the plugin contains all commands, flags and option which are available.

You can find it [here](root).

### Typical usecases
In this part, you can find examples for typical use cases for this application.

You can access it [here](usecases).

### Structure & Development
We invite anyone to further develop this tool to your likings. Please create us a ticket or fork the project. if you are
one of the contributors for this project, you can even push changes to the project. As there is
no constant development Team, we do not have any sort of development and deployment structure. However,
this section contains some tips on how to work with the code.

#### Structure
On a high level, kufast is structured in four parts:

- **cmd:** Contains classes that are required to generate the command line features of kufast (mostly cobra commands).
The initial execution for each program also starts from here.
- **clusterOperations:** Contains most of the operations to communicate directly with the cluster. In some
events, this communication is done within other classes as well, but the majority of the communication goes to this class.
- **objectFactory:** Contains functions to dynamically generate the manifest objects to be
deployed to your Kubernetes cluster.
- **tools:** Contains helper functions and standardized string messages throughout the program.

#### Roadmap
While I will only occasionally work on this project, there are one or two things that are on my roadmap regarding this
tool. If you plan to do changes, you may consider it and build your code accordingly:
- The clusterOperations package should be the only package that is communicating with the cluster. All scattered
functionality towards that should be included into this class.
- Furthermore, the clusterOperations package should be structured more object oriented. For each object we define in
kufast, there should be a type of this object. containing its information. This would make it much easier to handle the
information within kufast.
