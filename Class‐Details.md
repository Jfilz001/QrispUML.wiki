## Explanation

In the following chapter the details of the depicted classes are explained. Furthermore, interesting functionalities, attributes, constructors, methods, details and design choices are disclosed.

Dictionaries are written as Maps, since they serve the same purpose and are more generally seen in UML class diagrams.

Sometimes datatypes are listed with logical OR Operations (|) – this implies that due to the dynamic typing of the eDSL there are multiple datatypes possible.

The dunder methods or decorators have _&lt;<&gt;>_ descriptions in the diagram to describe the ground concept of the methods functionality.

Every class attribute that has already been described in the parent class will not be referenced in the child class in the diagrams.

In Python, class attributes describe what is in other statically typed object oriented languages considered to be a static method. When the documentations refers to class attributes it is refered to how classical object oriented languages define class attributes. Python class attributes are referred to as static methods, with an underlining.

## Backends

### Information about classes and methods

**‘BackendClient’** and every subclass of it implements a **‘run’** method (except for AQTBackend), taking a **‘‘QuantumCircuit’’** as **‘qc’** and a number of **‘shots’**. The **‘run’** method executes the **‘qc’**, delivering measurement results in form of a dictionary, mapping a bitstring to an integer. Some classes have slight variations on parameters.

### BackendClient

#### Class functionality:

**‘BackendClients’** allows connecting to Qunicorn backend servers \[6\].

#### Class attributes and constructor:

An object of the class can be instantiated by an IP-Adress as a String **‘api_endpoint’** and optionally providing a **‘port’** integer and **‘token’** string.

#### Details and design decisions:

**‘BackendClient’** is a central class in the Backends diagram, as many classes inherit from it.

### VirtualBackend

#### Class functionality:

As the name suggests, **‘VirtualBackend’** provides a virtual backend for circuit execution. It runs on the same machine as a separate Python thread. The structure of it allows the easy setup of wrappers for foreign or modified circuits. \[7\].

#### Class attributes:

It contains a function **‘run_func’** that receives a **‘‘QuantumCircuit’’**, an integer specifying the amount of shots and a token in the form of a string. It returns the counts as a dictionary  of bitstrings \[7\].

It also contains a **‘backend_server’** , which is only instantiated if no port is specified in the constructor.

#### Class Constructor:

The constructor instantiates the **‘run_func’** attribute and receives an optional **‘port’** integer.

#### Details and design decisions:

**‘VirtualBackend’** is inheriting the **‘BackendClient’**.

### BackendServer

#### Class functionality:

**‘BackendServers’** allow the convenient setup of a server relating to the **‘Qunicorn’** interface \[8\].

#### Class attributes and constructor:

It contains a function **‘run_func’** that receives a **‘‘QuantumCircuit’’**, an integer specifying the amount of shots and a token in the form of a string. It returns the counts as a dictionary  of bitstrings \[8\].

An **‘ip_address’** is optionally set for the listening socket that should be opened. By default the IP-address of the host machine is used \[8\].

A **‘port’** can be entered optionally, by default it is 9010 \[8\].

A bool variable **‘is_simulator’** specifies whether the results returned by the server are due to a simulator. It is normally set to true \[8\].

A Flask object is instantiated as **‘app’**. Flask provides a lightweight WSGI web application framework with the ability to scale up to complex applications \[9\]. The constructor implements methods for REST endpoints, that have not been included in the diagram.

A list of JSON objects are saved as ‘deployments’.

Finally a list of Maps which map Strings to any type named **‘jobs’**.

#### Details and design decisions:

**‘BackendServer’** is an attribute of **‘VirtualBackend’**, that is only instantiated if a port is given.

### QiskitBackend

#### Class functionality:

**‘QiskitBackend’** instantiates a **‘VirtualBackend’** using a Qiskit backend. This allows easy accesss to Qiskit backends throught the qrisp interface \[10\].

#### Class constructor:

It is optionally instantiated with 2 parameters:  
A ‘backend’ which is a AerSimulator object and a **‘port’**, which is by default none \[10\]. The class constructor also defines the method **‘run’**.

#### Details and design decisions:

The class does not have unique attributes and only implements the attributes from the parent class **‘BackendClient’**.

### QiskitRuntimeBackend

#### Class functionality:

**“This class instantiates a VirtualBackend using a Qiskit Runtime backend. This allows easy access to Qiskit Runtime backends through the qrisp interface. It is imporant to close the session after the execution of the algorithm”** \[11\].

Class constructor:  
It is instantiated with an **‘api_token’** string, an optional **‘backend’**, that can be either be a qiskit_ibm_runtime.Session or a qiskit.providers.BackendV2, an optional **‘channel’** String, which is “ibm_cloud” per default and an optional **‘mode’** String, being “job” per default. The class constructor also defines the method **‘run’**.

Class attributes  
The only attribute of this class is **‘session’**, a qiskit_ibm_runtime.Session object which is also depicted in the diagram.

#### Class methods:

**‘QiskitRuntimeBackend’** contains a **‘close_session’** method, which simply closes the attribute **‘session’.**

#### Details and design decisions:

**‘QiskitRuntimeBackend’** is inheriting the **‘BackendClient’**.

### BatchedBackend

#### Class functionality and methods:

“**This class tackles the problem that many physical backends have a high-overhead regarding individual circuit execution. This overhead typically comes from finite network latency, authentication procedures, compilation steps etc. Typically this overhead is remedied through supporting the execution of batches of circuits, which however doesn’t really fit that well into the Qrisp programming model, which shields the user from handling individual circuits and automatically decodes the measurement results into human readable labels.**

**In order to bridge these worlds and still allow automatic decoding, the BatchedBackend allows Qrisp users to evaluate measurements from a multi-threading perspective. The idea is here that the circuit batch is collected through several threads, which each execute Qrisp code until a individual backend call is required. This backend call is then saved until the batch is complete. The batch can then be sent through the .dispatch method, which resumes each thread to execute the post-processing logic**”\[12\].

Class constructor:

For instantiation it receives a function **‘batch_run_func’**, which is described in the documentation as: “**A function that recieves a list of tuples in the form list\[tuple\[‘QuantumCircuit’, int\]\], which represents the quantum circuits and the corresponding shots to execute on the backend. It should return a list of dictionaries, where each dictionary corresponds to the measurement results of the appropriate backend call**.” \[12\].

Class attributes:  
**‘batch_run_func’**, which is the function instantiated in the constructor. **‘batch’**, which is a list of tuples, that contain ‘QuantumCircuit’s and integers. **‘results_available’** as a bool and **‘result’**, which is implemented as a map which maps an integer to an integer.

#### Details and design decisions:

It inherits from **‘BackendClient’** and is the parent class of **‘AQTBackend’**.

### AQTBackend

#### Class functionality:

This class instantiates a **‘BatchedBackend’** using an AQT backend. This allows easy access to AQT backends through the qrisp interface. Using this backend requires addtional dependencies: **pip install qiskit-aqt-provider.** \[13\] (The documentation writes VirtualBackend, instead of BatchedBackend, which is false)

Class constructor:

The class can be instantiated with a **‘api_token’** string, a **‘device_instance’** string and a **‘workplace’** string. The constructor implements the method **‘run_batch_aqt’**, which is used to instantiate the parent constructor. It is not listed in the diagram, as it only serves it’s function in the constructor.

#### Details and design decisions:

The class does not have unique attributes and only implements the attributes from the parent class **‘BatchedBackend’**.

This concludes the **‘Backends’** UML class diagram.