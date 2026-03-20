## Explanation

In the following chapter the details of the depicted classes are explained. Furthermore, interesting functionalities, attributes, constructors, methods, details and design choices are disclosed.

Dictionaries are written as Maps, since they serve the same purpose and are more generally seen in UML class diagrams.

Sometimes datatypes are listed with logical OR Operations (|) – this implies that due to the dynamic typing of the eDSL there are multiple datatypes possible.

The dunder methods or decorators have _&lt;<&gt;>_ descriptions in the diagram to describe the ground concept of the methods functionality.

Every class attribute that has already been described in the parent class will not be referenced in the child class in the diagrams.

In Python, class attributes describe what is in other statically typed object oriented languages considered to be a static method. When the documentations refers to class attributes it is refered to how classical object oriented languages define class attributes. Python class attributes are referred to as static methods, with an underlining.

## Backends

<img width="1281" height="774" alt="Backends" src="https://github.com/user-attachments/assets/009bfaed-6eab-47c2-8191-02e8e40cf357" />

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
**‘batch_run_func’**, which is the function instantiated in the constructor. **‘batch’**, which is a list of tuples, that contain ‘QuantumCircuit’s and integers. **‘results_available’** as a bool and **‘result’**, which is implemented as a map which maps an integer to an integer. ‘**backend_exception**’ is an attribute which is empty by default, if it is not empty, an exception will be thrown in the ‘**run**’ method.

#### Class methods:

The class implements the following methods:

- ‘**run**’ – This method runs the the ‘**BatchedBackend**’ object.
- ‘**dispatched**’ – “**This method dispatches all collected queries and seubsequently resumes their threads.**” \[34\]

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

## Hamiltonian

<img width="1211" height="2574" alt="Hamiltonian" src="https://github.com/user-attachments/assets/338ad45c-ad6e-4e2d-81b7-28f5f4b5dabd" />

### Information about classes and methods:

The Hamiltonian class itself is an abstract class. It can be implemented by one of its 3 subclasses. All of them have a **‘terms_dict’** dictionary as the only class Attribute but provide many methods, particularly many methods that alter the syntax of the eDSL.

### Hamiltonian

#### Class functionality:

**“Central structure to facilitate treatment of quantum Hamiltonians**.” \[14\] This function provides the blueprint for implementation of the Hamiltonian datatypes.

Class constructor and methods:

The **‘Hamiltonian’** class constructor and methods are not implemented, as they simply pass. As stated previously, the **‘Hamiltonian’**only provides an abstract interface of a Hamiltonian datatype. Many methods alter the syntax, labelled with the **&lt;<operator&gt;>** annotation. Alteration of representations are labelled with the **&lt;<representation&gt;>** annotation. The methods are abstract, which is represented in _italics_ in the diagram.

#### Details and design decision:

**‘Hamiltonian’** is the parent class of **‘FermionicOperator’**, **‘BoundQubitOperator’**, **‘QubitOperator’**. It inherits from the **‘ABC’** module for abstract classes.

### FermionicOperator

#### Class functionality:

**“This class provides an efficient implementation of ladder term operators, i.e., operators of the form**

**where each term is a product of fermionic raising and lowering operators acting on the fermionic mode.”** \[15\]

#### Class constructor and attributes:

The class constructor of **‘FermionicOperator’** instantiates the **‘terms_dict’** dictionary, as empty by default. The Datatypes of the keys and values are undetermined and thus are referred to as Object.

#### Class methods:

The class implements many methods that change the object of the class and return a new **‘FernionicOperator’**. **‘Trotterization’** and **‘to_qubit_operator’** are also examples of the many uses this class brings.

#### Details and design decision:

Some class methods can be called, without instantiating the class, such as the **‘from_openfermion’** method. They are written with underscores in the documentation. The class has a method called **‘from_pyscf’**, which takes a pyscf object. The document specifies it as **‘pyscf.gto.mole.Mole‘** \[15\]. The class makes use of complex integers, which are simply referred to as **‘complex’.** Its parent class is the abstract class **‘Hamiltonian’.**

### BoundQubitOperator

#### Class functionality:

**“This class provides an efficient implementation of Pauli Hamiltonians acting on ‘QuantumVariable’s, i.e., Hamiltonians“** \[15\]

#### Class methods:

The class implements many methods that change the object of the class and return a new **‘BoundQubitOperator’**. **‘Trotterization’** and **‘ground_state_energy’** are also examples of the many uses this class brings.

#### Details and design decision:

The method **‘trotterization**, implements multiple functions and uses all of these functions to return a function. The class makes use of complex integers, which are simply referred to as **‘complex’.** The **‘measurement_data’** parameter of the method **‘get_measurement’** is most likely a dictionary that maps a bitstrings to integers, while it is hard to tell, this is why its datatype is Object. The parent class of **‘BoundQubitOperator’** is the abstract class **‘Hamiltonian’.**

### QubitOperator

#### Class functionality:

**“This class provides an efficient implementation of QubitOperators, i.e. Operators, that act on a qubit space . “** \[16\]

#### Class methods:

The class implements many methods that change the object of the class and return a new **‘QubitOperator‘.** With methods such as **‘to_array‘** or **‘to_sparse_matrix’** the class provides functionality to convert **‘QubitOperator’** objects into different representations.

#### Details and design decision:

Some class methods can be called, without instantiating the class, such as the **‘from_numpy_array’** method. They are written with underscores in the documentation. The class makes use of complex integers, which are simply referred to as **‘complex’.** The parent class of **‘QubitOperator’** is the abstract class **‘Hamiltonian’.**

This concludes the **‘Hamiltonian’** UML class diagram.

## Permeability

<img width="1311" height="911" alt="Permeability" src="https://github.com/user-attachments/assets/bb8fa3dd-192b-49a2-b4a5-414d5d589141" />


### Information about classes and methods

The **‘Permeability’** diagram is a collection of classes that provide the ability to represent a permeability DAGs (Directed Acyclic Graph), describing a clear hierarchical execution of a task \[17\]. This facilitates numerous powerful transformations such as parallelization, memory management, synthesis of uncomputation and many more use-cases \[18\]. Permeability is a property of quantum gates, that was initially introduced by Frauenhofer Institute in \[4\] and gives a formal meaning of what “constant” could mean for a quantum function \[18\]. For a more detailed understanding of Permeability, here is is a Definition out of \[4\]:

Definition 2.1 (Permeability):

A (composite) quantum gate _U_ is called Z-permeable in qubit _i_, if it commutes with the _Z_ operator on this qubit.

_U_ is permeable on qubit (1)

Similarly, _U_ is called X-permeable in qubit _i_ if it commutes with the _X_ operator on this qubit

### UnqompNode

#### Class functionality:

Described in the source code \[14\] as

**“This is the base class of the Nodes that appear in the Permeability DAG”**

It defines the core features of the Nodes for the Permeability DAG.

#### Class constructor and attributes:

The constructor receives and instantiates the **‘name’** String and **‘instr’** Instruction. Furthermore it defines an uninstantiated **‘UnqompNode’** as **‘uncomputed_node’**. It also sets a unique id as a **‘hash’**.

#### Class methods:

The **‘UnqompNode’** defines two methods: **‘\__hash_\_’** a dunder method, which returns the hash value of the object and **‘\__eq_\_’** a dunder method, which alters the functionality of the “==” operation by comparing the hash values of two **‘UnqompNodes’**.

#### Details and design decision:

The **‘UnqompNode’** is the parent class of **‘InstructionNode’**, **‘TerminatorNode’**, **‘DeallocNode’** and **‘AllocNode’.** It is the central class of the Permeability diagram.

### AllocNode

#### Class functionality and attributes:

Described in the source code \[14\] as:

**“Node which describes allocations.**

**The artificial attribute indicates, whether the Allocation node has been added**

**by the DAG construction function or whether it has been in the given ‘QuantumCircuit’”**

#### Class constructor and constructor:

The class constructor of **‘AllocNode’** initializes the **‘UnqompNode’** parent constructor and the bool attribute **‘artificial’.**

#### Class methods:

**‘AllocNode’** defines one method: **‘\__repr_\_’** a dunder method, which changes the official string representation of an object.

#### Details and design decision:

**‘AllocNode’** is the sub class of **‘UnqompNode’**.

### DeallocNode

#### Class functionality:

Described in the source code \[14\] as:

**“Node describing deallocations.”**

#### Class constructor:

The class constructor of **‘DeallocNode’** initializes the **‘UnqompNode’** parent constructor.

#### Class methods:

**‘DeallocNode’** defines one method: **‘\__repr_\_’** a dunder method, which changes the official string representation of an object.

#### Details and design decision:

**‘DeallocNode’** is a sub class of **‘UnqompNode’**.

### TerminatorNode

#### Class functionality:

Described in the source code \[14\] as:

**“Node describing terminations.”**

#### Class constructor and attributes:

The class constructor of **‘TerminatorNode’** initializes the **‘UnqompNode’** parent constructor and receives the ‘**qubit’** attribute.

#### Class methods:

**‘TerminatorNode** defines one method: **‘\__repr_\_’** a dunder method, which changes the official string representation of an object.

#### Details and design decision:

**‘TerminatorNode** is a sub class of **‘UnqompNode’**.

### TerminatorNode

#### Class functionality and attributes:

Described in the source code \[14\] as:

**“Node describing terminations.”**

#### Class constructor and attributes:

The class constructor of **‘TerminatorNode’** initializes the **‘UnqompNode’** parent constructor and receives the ‘**qubit’** attribute.

#### Class methods:

**‘TerminatorNode** defines one method: **‘\__repr_\_’** a dunder method, which changes the official string representation of an object.

#### Details and design decision:

**‘TerminatorNode** is a sub class of **‘UnqompNode’**.

### InstructionNode

#### Class functionality:

Described in the source code \[14\] as:

**“Node describing instructions.”**

#### Class constructor:

The class constructor of **‘InstructionNode’** initializes the **‘UnqompNode’** parent constructor.

#### Class methods:

**‘InstructionNode** defines one method: **‘\__repr_\_’** a dunder method, which changes the official string representation of an object.

#### Details and design decision:

**‘InstructionNode’** is a sub class of **‘UnqompNode’**.

### PermeabilityGraph

#### Class functionality:

Described in the source code \[14\] as:

**“This class represents the Permeability Graph**

**As a subclass of networkx's DiGraph, it can be processed by**

**many of networkx's algorithms.“**

#### Class constructor and attributes:

The class constructor of **‘PermeabilityGraph’** instantiates its parents class **‘nx.DiGraph’** constructor. Furthermore the only attribute **‘recent_node_dic’** is instantiated with the function **‘dag_from_qc’**, which is from the same **‘permeability_dag.py’** file but not from the class. It is called with the received parameters **‘qc’** as a **‘Quantum Circuit’** and **‘remove_artificials’** as a bool, which is by default false.

#### Class methods:

The class methods provide functionality to visualize, convert, determining qubits, copying and many more operations with a permeability DAG.

#### Details and design decision:

Its parents class is **‘nd.DiGraph’**. The **‘recent_node_dic’** maps classical bit or qubits to UnqompNode.

This concludes the **‘Permeability** UML class diagram.

## Operations

<img width="1412" height="2094" alt="Operations" src="https://github.com/user-attachments/assets/b7ebe95a-9980-49de-a5ba-6b7da8663724" />

### Information about classes and methods

The **‘Operations’** is one of the most central diagrams within the Qrisp framework. It is an especially important diagram as it defines the operations that can be applied to a quantum circuit. Central of this class is the **‘Operation’** class, practically every class inherits from it. Operations are used on a **‘‘QuantumCircuit’’** object, as quantum gates, measurements or classical logic gates \[19\].

### Operation

#### Class functionality:

As described in the qrisp documentation:

  
“This class describes operations like quantum gates, measurements or classical logic gates. Operation objects do not carry information about which Qubit/Clbits they are applied to. This can be found in the Instruction class, which is a combination of an Operation object together with its operands.” \[19\]

#### Class constructor and attributes:

The class constructor is built with the following attributes, described in the Qrisp-documentation as:

“Operation objects consist of five basic attributes:

- .name : A string identifying the operation
- .num_qubits : An integer specifying the amount qubits on which to operate
- .num_clbits : An integer specifying the amount of classical bits on which to operate.
- .params : A list of floats specifying the parameters of the Operation
- .definition : A [‘QuantumCircuit’](https://www.qrisp.eu/reference/Circuit%20Manipulation/QuantumCircuit.html#quantumcircuit). For synthesized (i.e. non-elementary) operations, this ‘QuantumCircuit’ specifies the operation.” \[19\]

  
Additionally an ‘**init_op**’ object is optionally received. Although these are the attributes received by the constructor the class has a few more attributes: ‘**abstract_params**’, which are represented as a list of Sympy Symbols \[20\], ‘**is_qfree**’ a bool describing if the unitary is a permutation matrix \[14\]. ‘**permeability**’ is a dict that maps integers, representing the indices of qubits to a bool, depending if it is permeable on that qubit. ‘**Unitary**’ is an ndarray, describing the unitary of the operation. The last available attribute is ‘**lambdified_params**’, which is a list of functions. ‘**Unitary**’ and ‘**lambdified_params**’ are both set within if-junctions and thus declared as “dynamically set” in an annotation within the diagram.

#### Class methods:

The class has many useful methods. The methods give possibilities to manipulate the Operation and to get further information, such as the inverse or unitary. A ‘**Operation’** object can also be converted into a ‘**ClControlledOperation’**, with the method ‘**c_if**’.

#### Details and design decision:

The ‘**Operation**’ class is central of the diagram. With the ‘**append**’ method from ‘**QuantumCircuit**’ it is possible to apply these objects to a quantum circuit. A ‘**QuantumCircuit**’ can be converted to a ‘**Operation**’ object with the ‘**to_gate**’ function of the ‘**QuantumCircuit**’. Its sub classes are:  

- **PTControlledOperation**
- **ControlledOperation**
- **CustomControlOperation**
- **GZZ_wrapper**
- **GXX_wrapper**
- **QuasiRZZ**
- **U3Gate**
- **CLControlledOperation**
- **ConjugatedOperation**
- **GidneyLogicalAND**
- **GraySynthGate**
- **JonesToffoli**
- **LogicSynthGate**
- **StimNoiseGate**
- **ParityOperation**

### PTControlledOperation

#### Class functionality:

As described in the source code:

“This class describes phase tolerant controlled operations.

Phase tolerant means that the unitary can take the form

\[D_0, 0, 0, 0\]

\[0, D_1,0, 0\]

\[0, 0, D_2, 0\]

\[0, 0, 0, U\]

Where U is the operation to be controlled and D_i are diagonal operators.” \[14\]

#### Class constructor and attributes:

The class constructor has 4 parameters, an ‘Operation’ as ‘**base_operation**’, an optional integer ‘**num_ctrl_qubits**’ with 1 by default, an optional integer or String ‘**ctrl_state’**, which is by default -1 and an optional String or function ‘**method’**, which is “auto” by default. ‘**num_ctrl_qubits**’ is the range for the class attribute List ‘**controls**’. Every other parameter has a respective class attribute.

#### Class methods:

The class implements the methods from its parents class respectively to its ‘**PTControlledOperation**’ versions.

#### Details and design decision:

Two attributes of the class are surrounded by round brackets. Because this part of the code is unreachable, it was decided is not of relevance. The class ‘**ControlledOperation**’ inherits from this class.

### ControlledOperation

#### Class functionality:

As described in the source code:

“**Class to describe controlled operation**

**Very similar to phase tolerant operations but with a more specific naming**

**convention, inversion algorithm and unitary generation algorithm.**” \[14\]

#### Class constructor and attributes:

The class constructor has 4 parameters, an ‘**Operation**’ as ‘**base_operation**’, an optional integer ‘**num_ctrl_qubits**’ with 1 by default, an optional integer or String ‘**ctrl_state’**, which is by default -1 and an optional String or function ‘**method**’, which is “gray” by default. Every attribute is getting passed to the parent constructor. The class doesn’t have any attributes of itself.

#### Class methods:

This class contains two methods: ‘**inverse**’ and ‘**get_unitary**’

#### Details and design decision:

‘**ControlledOperation**’ is the subclass of ‘**PTControlledOperation**’

### CustomControlOperation

#### Class functionality:

The class extends Operations and creates a custom, control-style quantum operation based on an existing operation. It’s behavior depends on the flag ‘**targeting_control**’.

#### Class constructor and attributes:

The constructor has two cases depending on the bool ‘**targeting_control**’. When ‘**targeting_control**’ is false, the class adds an extra control qubit and shift the original operation onto the remaining qubits. If it is true, the operation is wrapped exactly as it is with no additional qubits or structural changes. The constructor also instantiates two attributes, that are unique to the class: the bool ‘**targeting_control**’ and the ‘**init_op**’ Operation.

#### Class methods:

The class has two methods, ‘inverse’ creating the inverse of the Operation and ‘**copy’**, creating a copy of the ‘**CustomControlOperation**’

#### Details and design decision:

This class inherits from ‘**Operation**’. There is also an aggregation, due to the ‘**init_op**’ object.

### GZZ_wrapper

#### Class functionality:

The ‘**GZZ_wrapper**’ is a multiqubit GZZ-Gate. A GZZ-Gate is in it’s core a collection of RZZ-Gates which phases are implemented in a matrix.

#### Class constructor and attributes:

The constructor has two parameters: ‘**n**’, an Integer and ‘**ch**i’ a matrix of floats, here declared as a List in a List with the type float.

#### Class methods:

The class does not have methods

#### Details and design decision:

It is unclear for what the ‘**n**’ integer is being used for, as it does not reappear in the code again. The class does not implement any methods but in the source code the ‘**GZZ_converter’** method is very close to it \[14\].

### GXX_wrapper

#### Class functionality:

The ‘**GXX_wrapper**’ is a multiqubit GXX-Gate. A GXX-Gate is in its core a collection of RXX-Gates which phases are implemented in a matrix.

#### Class constructor and attributes:

The constructor has two parameters: ‘**n**’, an Integer and ‘**chi**’ a matrix of floats, here declared as a List in a List with the type float.

#### Class methods:

The class has a ‘**inverse**’ method, that returns the inverse.

#### Details and design decision:

It is unclear for what the ‘**n**’ integer is being used for, as it does not reappear in the code again. The method GXX_converter in the source code is very close related to it \[14\].

### QuasiRZZ

#### Class functionality:

‘**QuasiRZZ**’ is a custom ‘**Operation**’ that behaves like an RZZ-type interaction, implemented using a sequence of two CNOTs and a phase gate. It also supports controlled versions of this operation.

#### Class constructor:

The class constructor has one parameter ‘**angle**’ which can be a float or a sympy.Symbol.

#### Class methods:

The class has two methods, an ‘**inverse**’ method, which returns the inverse and a ‘**control**’ method that returns either a ‘**PTControlledOperation**’ or a ‘**ControlledOperation**’

#### Details and design decision:

The class has no unique attributes. It inherits from ‘**Operation**’.

### StimNoiseGate

#### Class functionality:

As described in the Qrisp source code \[34\]:

“Class for representing Stim errors in Qrisp circuits. This class is used to wrap Stim instructions into Qrisp Operations. These operations are effectively identity gates (they have an empty definition) but carry the information about the Stim noise channel. When converted to Stim circuits, these operations are replaced by the corresponding Stim instruction.”

#### Class constructor:

The class constructor receives 3 parameters:

- Stim_name: String – this parameter is the name of the Stim error gate \[34\]. This attribute gets instantiated.
- params: float -  “The parameters of the error channel (e.g. error probability). Further details about the semantics of the parameters can be found in the ‘Stims gate reference https://github.com/quantumlib/Stim/blob/main/doc/gates.md#noise-channels’” \[34\]
- pauli_string: String – “A string of Pauli operators (e.g. \`\`XX\`\`) for correlated errors.” \[34\] This attribute gets instantiated and is optional.

#### Class methods:

The class methods are as follows:

- ‘**inverse**’ – this method throws an exception
- ‘**control**’ – this method throws an exception
- ‘**c_if**’ – this method throws an exception

#### Details and design decision:

This class inherits from the ‘**Operation**’ class.

### U3Gate

#### Class functionality:

The ‘**U3Gate**’ class implements a gate a generic single-qubit rotation gate with 3 Euler angles. \[21\]

#### Class constructor and attributes:

The class attributes are ‘**theta**’, ‘**phi’**, ‘**lamb**’, which are floats. The get instantiated by the class constructor, which has ‘**theta**’, ‘**phi**’ and ‘**lamb**’ as parameters. Additionally the constructor has the following parameters: a String ‘**name**’, which is “u3” by default and a ‘**global_phase**’, which can be an ‘**Expr**’ or a float.

#### Class methods:

The class has three methods: ‘**inverse**’, which returns the inverse, ‘**get_unitary**’ which returns the unitary and a ‘**bind_parameters**’ method which evaluates the symbolic parameters of a ‘**U3Gate**’, returning a U3Gate

#### Details and design decision:

This class inherits from ‘**Operation**’ and is the parent class of ‘**PauliGate**‘

### PauliGate

#### Class functionality:

The ‘**PauliGate’** class implements the X, Y, and Z Pauli Gates.

#### Class constructor:

The constructor receives a string ‘**name**’, which dictates the type of Pauli Gate of the object.

#### Class methods:

The class has two methods: ‘**inverse**’, which returns the Inverse of the Pauli Gate and a dunder method ‘**\__repr__**’ which alters the way a ‘**PauliGate**’ Object is represented.

#### Details and design decision:

The ‘**PauliGate**’ class inherits from ‘**U3Gate**’. The class has no unique attributes.

### CLControlledOperation

#### Class functionality:

The ‘**CLControlledOperation**’ class constructs a classically-controlled version of a ‘Operation’ object. The gate is only executed when a set of classical bits match a specified control state.

#### Class constructor and attributes:

The constructor receives an Operation ‘**base_op**’, an integer ‘**num_control**’ and an integer ‘**ctrl_state**’, which are instantiated as class attributes.

#### Details and design decision:

The ‘**CLControlledOperation**’ class inherits from ‘**Operation**’ and has no unique methods. There is an aggregation between ‘**CLControlledOperation**’ and ‘**Operation**’, because a ‘**CLControlledOperation**’ couldn’t exist without an Operation, but the ‘**Operation**’ can still persist without the ‘**CLControlledOperation**’.

### ConjugatedOperation

#### Class functionality:

The class ‘**ConjugatedOperation**’ provides a data structure for two Gates to be conjugated with each other by receiving a “conjugator” and “conjugand”.

#### Class constructor and attributes:

The class receives two ‘**‘QuantumCircuit’**’ objects: ‘**conjugation_circ**’ and ‘**content_gate**’. These objects which are instantiated as ‘**Operation**’ objects ‘**conjugation_gate**’ and ‘**content_gate**’ with the ‘**to_gate**’ method of ‘**‘QuantumCircuit’**’. The constructior then calls the parents constructor with conjugated_gate as the definition.

#### Class methods:

‘**ConjugatedOperation**’ provides two methods: ‘**control**’ and ‘**inverse**’.

#### Details and design decision:

The ‘**ConjugatedOperation**’ class inherits from ‘**Operation**’. There is an aggregation between ‘**ConjugatedOperation**’ and ‘**Operation**’, because a ‘**ConjugatedOperation**’ couldn’t exist without an Operation, but the ‘**Operation**’ can still persist without the ‘**ConjugatedOperation**’.

### GidneyLogicalAND

#### Class functionality:

The class ‘**GidneyLogicalAND**’ defines a an ‘**Operation**’ for a logical “AND” condition between two Qubits. It uses specific quantum algorithms such as the Margolus-algorithm and provides functionality to invert and compile operations.

#### Class constructor and attributes:

The constructor receives a bool ‘**inv**’ which is false by default and a string ‘**ctrl_state**’ which is by default “11”. These parameters are instantiated as the class attributes.

Class methods:

The class contains two methods: ‘**inverse**’ and ‘**recompile**’.

#### Details and design decision:

The class inherits from ‘**Operation**’.

### GraySynthGate

#### Class functionality:

The class provides a data structure to synthesize Gray Gates, optionally with target phases and phase tolerance.

#### Class constructor and attributes:

The constructor receives a List out of floats or Expr ‘**target_phases**’ and a bool ‘**phase_tolerant**’ which is by default false. These parameters are instantiated as the class attributes.

Class methods:

The class contains two methods: ‘**control**’ and ‘**inverse**’.

#### Details and design decision:

The class inherits from ‘**Operation**’.

### JonesToffoli

#### Class functionality:

As described in the source code:

“**Implementation of the T-Depth 1 Toffoli found in** [**https://arxiv.org/pdf/1212.5069.pdf**](https://arxiv.org/pdf/1212.5069.pdf)” \[14\]

#### Class constructor:

The class constructor receives one parameter ‘**ctrl_state**’, which can either be an integer or a string. It is by default “11”. It constructs an “uncompiled_jones_toffoli” by appending a x gates to a ‘**‘QuantumCircuit’**’ first and second qubit and then adding an “amy_toffoli” ‘**‘QuantumCircuit’**’.

#### Class methods:

The class has two methods: ‘**recompile**’ and ‘**inverse**’.

#### Details and design decision:

The class has no unique attributes and inherits from ‘**Operation**’

### LogicSynthGate

#### Class functionality:

The class ‘**LogicSynthGate**’ combines an ‘**Operation**’ and a truth table and creates a new ‘**Operation**’. It can be phase tolerant too.

#### Class constructor and attributes:

The class constructor receives 3 parameters, an ‘**Operation**’ as ‘**init_op**’, a ‘**TruthTable**’ as ‘**tt**’ and a bool as ‘**phase_tolerant**’, of which the last two get instantiated as class attributes. ‘**phase_tolerant**’ is ‘**logic_synth_method**’.

#### Class methods:

The class provides an ‘**inverse**’ method.

#### Details and design decision:

The class inherits from ‘**Operation**’ and has an composition to an object of ‘**TruthTable**’. This is because a ‘**TruthTable**’ for the ‘**LogicSynthGate**’ could not exist without a ‘**LogicSynthGate**’.

### ParityOperation

#### Class functionality:

The class is described in the Qrisp source code \[34\]

“Operation class representing a Stim parity instructions (DETECTOR or OBSERVABLE_INCLUDE). This operation is used to interface with Stim's DETECTOR and OBSERVABLE instructions during the conversion process. It acts as a placeholder in the Qrisp QuantumCircuit. The operation takes n input clbits (the measurements to compute parity of). Parity results are tracked via ParityHandle objects returned by jaspr.to_qc()."

#### Class constructor and attributes:

The constructor receives 3 parameters:

- ‘**num_inputs: int**’ – This parameter creates a definition ‘**QuantumCircuit**’ that is later used in the parents constructor
- ‘**expectation: int = 0**’ – this parameter is by default 0 and gets instantiated. It is not used within the class
- ‘**observable: bool = false**’ – this parameter is by default false and gets instantiated. It is not used within the class

#### Details and design decision:

This class implements no methods. It inherits from the ‘**Operation**’ class

### TruthTable

#### Class functionality:

As described in the source code:

“**Class to describe truth tables. Can be intialized with a list of bitstrings, or a numpy array with 1 and 0s or a sympy expression.**” \[14\]

#### Class constructor and attributes:

The constructor receives a ‘**init_object’**, that can be either a sympy expression, a list of strings or a numpy array. The attributes are dynamically set, depending on the if-junctions. The attributes are the following: ‘**expr’**, which is an sympy expression, ‘**str_l**’ which is a list of strings, ‘**n_rep**’ which is a numpy array, ‘**shape**’ which is a ‘**\_ShapeT_cp**’ (numpy datatype) and ‘**bit_amount**’ which is an integer.

#### Class methods:

The class has many methods: logical methods like ‘**cofactors**’, ‘**swap_col**’, ‘**calc_complexity**’ but also synthesize methods such as ‘**q_synth**’ or ‘**gate_synth**’. The class also contains two _dunder methods_: ‘**\__repr__**’, which changes the way a ‘**TruthTable**’ object is printed or represented as a string. The second dunder method ‘**or**’ alters the logic of the logical OR operation between two ‘**TruthTable**’ objects.

#### Details and design decision:

While this class is not an Operation it is closely related to the ‘**LogicSynthGate**’ and thus has been picked up into the ‘**Operations**’ diagram. The class is an composition object for the class ‘**LogicSynthGate**’.

This concludes the ‘**Operations**’ UML class diagram.

## QuantumManagement

<img width="1722" height="3454" alt="QuantumManagement" src="https://github.com/user-attachments/assets/3054a16d-05db-44b7-bfd2-acea62d86109" />

### Information about classes and methods

The **‘QuantumMangagement’** diagram is a very important diagram within the Qrisp framework. It contains central classed such as the **‘QuantumCircuit’** or ‘**QuantumSession**’ class, that provide some of the most basic functionalities of circuit and session management of Qrisp \[22\]. **‘QuantumCircuit’** work with Lists of qubits and classical bits and provide the basic structure for measurement of a circuit. ‘**QuantumCircuit**’ objects need to run within a **‘QuantumSession’**. Additionally ‘**Instruction**’ as well as ‘**GroupedInstruction**’ are also displayed in the diagram with the addition of ‘**QuantumState**’ and ‘**BufferedQuantumState**’.

### QuantumCircuit

#### Class functionality:

The **‘QuantumCircuit’** class in Qrisp is used to describe and construct quantum circuits.  
Its design and naming closely follow Qiskit’s **‘QuantumCircuit’**, enabling strong interoperability. \[23\]

#### Class constructor and attributes:

The class instantiates 2 parameters. The parameters ‘**num_qubits’** and ‘**num_clbits**’ are integers, which determine the amount of qubits or classical bits assigned to a **‘QuantumCircuit’** object. The attributes of the class are:

‘**qubit_index_counter: ndarray’**  
An array used to keep track of the indices assigned to qubits within the circuit. It ensures that each qubit receives a unique and consistent index.

‘**clbit_index_counter: ndarray’**  
Similar to the qubit counter, this array tracks the indices of classical bits in the circuit, ensuring correct mapping and ordering.

‘**xla_mode: int’**  
An integer flag determining whether the circuit is operating in XLA-compatible mode. This can influence how operations are constructed or validated.

‘**abstract_params: Set\[sympy.Symbol\]’**  
A set containing all symbolic parameters used within the circuit. These parameters typically come from SymPy and allow for parameterized gates or symbolic analysis.

‘**qubits: List\[Qubit\]’**  
A list of all quantum bits that belong to the circuit. Each element is a Qubit object representing a physical or logical qubit.

‘**clbits: List\[Clbit\]’**  
A list of classical bits associated with the circuit. These are used for measurement outcomes or classical control flow.

‘**data: List\[Instruction\]’**  
A sequential list of all instructions applied to the circuit. Each instruction includes an operation (e.g., a gate or measurement) and its target qubits and/or clbits.

#### Class methods:

In the qrisp documentation for ‘**QuantumCircuit**’ methods are divided into:

- Constructing ‘QuantumCircuit’s
- Evaluating ‘QuantumCircuit’s
- Interfacing
- Operation application methods

##### Constructing ‘QuantumCircuit’s:

- ‘**append**’ — append an arbitrary Operation or Instruction to the circuit
- ‘**to_op’** — convert the entire circuit into an Operation object.
- ‘**to_gate**’ — convert the circuit into a “gate” (i.e. an operation) — like to_op, but with the restriction that the circuit must not contain classical bits (mirroring Qiskit’s semantics).
- ‘**add_qubit**’ — add a new quantum bit (Qubit) to the circuit.
- ‘**add_clbit**’ — add a new classical bit (Clbit) to the circuit.
- ‘**copy**’ — generate a deep copy of the circuit (i.e. duplicate the circuit, including its qubits, classical bits and instructions).
- ‘**clearcopy**’ — create a copy of the circuit’s qubits and classical bits, but with **no instructions** — i.e. an “empty” circuit with the same registers.
- ‘i**nverse**’ — returns the inverse (dagger) of the quantum circuit (i.e. the reversed circuit with inverted operations).
- ‘**extend**’ — extend (concatenate) this circuit with another ‘QuantumCircuit’, optionally applying a translation dictionary (e.g. mapping bits) to integrate them.
- ‘**bind_parameters**’— for circuits with symbolic (abstract) parameters: return a new circuit where specified symbolic parameters (e.g. Sympy symbols) are bound to concrete values.
- ‘**transpile**’ — transpiles the ‘QuantumCircuit’ in the sense that there are no longer any synthesized gate objects.

##### Evaluating ‘QuantumCircuit’s:

- **'run'** — runs the circuit on a backend and returns measurement results.
- **'statevector_array'** — simulates the circuit and returns the statevector as a NumPy array.
- **'get_unitary'** — computes the unitary matrix of the circuit.
- **'compare_unitary'** — compares this circuit’s unitary to another circuit’s unitary.
- **'depth'** — returns the circuit depth.
- **'t_depth'** — returns the T-depth of the circuit.
- **'cnot_depth'** — returns the CNOT-depth of the circuit.
- **'num_qubits'** — returns the number of qubits in the circuit.
- **'count_ops'** — returns a count of all gate types in the circuit.
- **'to_latex'** — produces a LaTeX representation of the circuit.
- **'qasm'** — exports the circuit in QASM format.

##### Interfacing:

- **'from_qiskit'** — creates a ‘QuantumCircuit’ from an existing Qiskit circuit.
- **'from_qasm_str'** — constructs a ‘QuantumCircuit’ from a QASM string.
- **'from_qasm_file'** — loads a ‘QuantumCircuit’ from a QASM file.
- **'to_qiskit'** — converts the circuit into a Qiskit ‘QuantumCircuit’.
- **‘to_pennylane’** — method to convert the given ‘QuantumCircuit’ to a Pennylane Circuit.
- **‘to_pytket’** — method to convert the given QuantumCircuit to a PyTket Circuit.

##### Operation application methods:

- **'measure'** — adds a measurement operation to one or more qubits, optionally storing results in classical bits.
- **'x'** — applies a Pauli-X (NOT) gate to the target qubit(s).
- **'y'** — applies a Pauli-Y gate to the target qubit(s).
- **'z'** — applies a Pauli-Z gate to the target qubit(s).
- **'h'** — applies a Hadamard gate, creating equal superpositions.
- **'cx'** — applies a controlled-X (CNOT) gate with one control and one target.
- **'cy'** — applies a controlled-Y gate.
- **'cz'** — applies a controlled-Z gate.
- **'mcx'** — applies a multi-controlled X gate with arbitrarily many control qubits.
- **'ccx'** — applies a Toffoli gate (double-controlled X).
- **'rx'** — applies a rotation around the X axis.
- **'ry'** — applies a rotation around the Y axis.
- **'rz'** — applies a rotation around the Z axis.
- **'p'** — applies a phase gate.
- **'cp'** — applies a controlled-phase gate.
- **'u3'** — applies a general single-qubit U3 rotation (general Euler-rotation gate).
- **'swap'** — swaps the states of two qubits.
- **'t'** — applies a T-gate (pi/8 phase).
- **'t_dg'** — applies the inverse of the T-gate.
- **'s'** — applies an S-gate (sqrt(Z) phase).
- **'s_dg'** — applies the inverse of the S-gate.
- **'sx'** — applies the square-root of X gate.
- **'sx_dg'** — applies the inverse of the SX gate.
- **'rxx'** — applies a two-qubit XX-rotation.
- **'rzz'** — applies a two-qubit ZZ-rotation.
- **'xxyy'** — applies a parameterized XXYY-rotation on two or more qubits.
- **'reset'** — resets qubits to the computational |0⟩ state.
- **'unitary'** — applies an arbitrary custom unitary matrix to specific qubits.
- **'gphase'** — applies a global phase to the entire state.
- **'id'** — applies an identity operation (no-op), useful for alignment or placeholders.

#### Details and design decisions:

The class contains many methods, some of them are static, which is underlined in the diagram. There is also a dunder method ‘**\__str__**’, which changes the representation of the object. ‘**QuantumCircuit**’ has three compositions to ‘**Qubit**’, ‘**Clbit**’ and ‘**Instruction**’ because they don’t cease to have functionality without a circuit. They only find purpose within a context, such as a ‘**QuantumCircuit**’ object. Additionally it is the parent class of ‘**‘QuantumSession’**’.

### QuantumSession

#### Class details:

**“The ‘QuantumSession’ class manages the life cycle of ‘QuantumVariable’s and enables features such as QuantumEnvironments or Uncomputation.**” \[24\]

#### Class constructor and attributes:

The class constructor is receiving an optional single attribute called ‘backend’, which is a ‘**BackendClient’**, instantiated as ‘backend’. The class attributes are:

‘**qv_list: List\[‘QuantumVariable’\]’**  
A list of all quantum variables created within this session. Used to track and manage all active qubits/quantum data objects.

‘**env_stack: List\[QuantumEnvironment\]**’  
A LIFO stack of currently active quantum environments. Used to manage nested blocks or context-dependent operations.

‘**uncomp_stack: List\[‘QuantumVariable’\]**’  
A stack of quantum variables that still need to be uncomputed, i.e., whose computation should be reversed. Relevant for reversible programming.

‘**qs_tracker: List\[weakref.ReferenceType\]**’  
Weak references to additional ‘QuantumSession’s or linked objects, preventing cyclic references. Supports memory management.

‘**will_be_uncomputed: bool’**  
Indicates whether the session is currently in a region where automatic uncomputation is applied. Controls reversible-flow optimizations.

‘**shadow_sessions: List\[‘QuantumSession’\]’**  
A list of sessions running as “shadow copies,” used for parallel tracking, caching, or theoretical simulation.

‘**deleted_qv_list: List\[‘QuantumVariable’\]**’  
A list of quantum variables that have been deleted or released. Used for debugging, logging, or memory tracking.

#### Class methods:

‘**register_qv**’ – Registers a ‘QuantumVariable’ in the session with a given size.

‘**get_qv**’ – Retrieves a ‘QuantumVariable’ by its string key.

‘\__**str__**’ – a dunder method, changing the string representation of the ‘QuantumSession’.

‘**get_depth_dic**’ – Returns a dictionary describing circuit depth information.

‘**add_qubit**’ – Adds a new qubit to the session (or registers an existing one).

‘\__**call__**’ – a dunder method, that returns the current ‘QuantumSession’ when invoked.

‘**add_clbit**’ – Adds a classical bit to the session (or registers an existing one).

‘**request_qubits’** – Requests and allocates a specific number of qubits, optionally naming them.

‘**clear_qubits**’ – Clears or frees the given qubits, optionally verifying safety.

‘**delete_qv**’ – Deletes a ‘QuantumVariable’ from the session, with optional verification.

‘**cnot_count**’ – Returns the number of CNOT gates present in the current circuit.

‘**get_local_qvs**’ – Returns a list of ‘QubitVariable’ objects local to the current environment.

‘**logic_synth**’ – Performs logic synthesis based on a truth table onto given input/output qubits.

‘\__**eq__**’ – a dunder method, that compares this ‘QuantumSession’ to another one for equality.

‘**append**’ – Appends an instruction or operation to the circuit with associated qubits, clbits, and parameters.

‘\__**getitem__**’ – a dunder method, that retrieves a ‘QuantumVariable’ via dictionary-like indexing.

‘**clear_data**’ – Clears all quantum/classical data tracked by the session.

‘**statevector**’ – Computes and returns the session’s statevector, optionally plotting it.

‘**compile**’ – Compiles the session into a QuantumCircuit with various optimization options.

‘\__**del__**’ – a dunder method, that is called on deletion of the ‘QuantumSession’ (cleanup).

‘\__**hash__**’ – a dunder method, that returns a hash value for the session (for use in sets/maps).

‘\__**setattr__**’ – a dunder method, that intercepts attribute setting to manage session-specific behavior.

‘**get_active_quantum_session**’ – a static method, that returns weak references to currently active ‘QuantumSession’s.

#### Details and design decisions:

‘**QuantumSession**’ has 3 aggregations and 2 compositions. ‘**weakref.ReferenceType**’ is an aggregation because the referenced objects aren’t objects of the ‘**QuantumSession**’ itself. ‘**BackendClient**’ is too is an aggregation, because a ‘**BackendClient**’ can have multiple ‘**QuantumSession**’ objects. ‘**QuantumVariable**’ is a composition, because the lists could not exist outside of the ‘**QuantumSession**’. ‘**QuantumEnvironment**’ is also a composition, because while can still exist without a ‘**QuantumSession**’, it would not make sense. The ‘**shadow_sessions’** can exist without the main session, thus it is an aggregation.

The class inherits from QuantumCircuit.

### Instruction

#### Class functionality:

“**This class combines Operation objects with their operands (ie. qubits and classical bits). The data attribut of the QuantumCircuit class consists of a list of Instructions.**“ \[25\]

#### Class constructor and attributes:

The class constructor is receiving a ‘**Operation**’ object as ‘**ob**’, and optionally a list of ‘**Qubit**’ objects and a list of ‘**Clbit**’ objects. These get instantiated as class attributes.

#### Class methods:

The class contains 5 methods:

‘**merge**’ – delivers an ‘**Instruction**’ combining this ‘**Instruction**’ with another ‘**Instruction**’.

‘**copy**’ – delivers the copied ‘**Instruction**’.

‘**inverse**’ – delivers the inversed ‘**Instruction**’.

‘**\__str_\_’** – a dunder method changing the representation of the string representation of ‘**Instruction**’

‘**\__repr**\__’ – a dunder method that delivers an unambiguous, developer-oriented representation of an ‘**Instruction**’ object.

#### Details and design decisions:

The class has a aggregation to ‘**Operation**’, because the ‘**op**’ can exist outside of the ‘**Instruction**’ object. The ‘**qubits**’ and ‘**clbits**’ attributes have a composition, because the classes do not provide functionality without a context, here ‘**Instruction**’. The class does not inherit.

### GroupedInstruction

#### Class functionality:

From the qrisp source code \[14\]:

“**This class is supposed to describe a group of instructions. The idea behind the grouping is that grouping instructions together allows to precalculate their unitary. This saves alot of time because applying a medium size unitary on a large statevector is more efficient than applying many small unitaries.**”

#### Class constructor:

The class constructor receives a ‘**QuantumCircuit**’ as ‘**int_qc**’, a list of integers as ‘**indices**’ and an optional list of qubits as ‘**qubits**’.

#### Class attributes:

The class attributes are:

- ‘**gate_signature_list: List\[Object\]**’ – this attribute isn’t used in the class
- ‘**qubits: List\[Qubit\]’** – these qubits are the unique qubits of the ‘**int_qc**’ instruction
- **‘instr_list: List\[Instruction\]’** \- these instructions are the source data of ‘**int_qc’**
- **‘indices: List\[Integer\]’** – these indices are the received ‘**indices**’
- **‘gain: int**’ – this gain means how beneficial it is to group the instructions.
- ‘**instruction: Instruction’** – this instruction wraps all grouped gates into a single composite operation that replaces the original sequence of instructions in the circuit.

#### Class methods:

The class contains one method:

‘**get_instruction**’ – delivers all grouped gates into a single composite operation as a ‘**Instruction**’.

#### Details and design decisions:

The class has a aggregation to ‘**Instruction**, because the ‘**intr_list**’ objects can exist outside of the ‘**GroupedInstruction**’ object. The ‘**qubits**’ attributes has a composition, because the class does not provide functionality without a context. The class does not inherit.

### QuantumState

#### Class functionality:

From the Qrisp documentation \[14\]:

“**This class describes a quantum state. This is achieved by another class, the TensorFactor. Each qubit initially has its own tensor factor. When an entangling operation is executed, the TensorFactors can be entangled. We then have the situation that two qubits are described by the same TensorFactor**.”

#### Class constructor and attributes:

The class constructor receives an integer ‘**n**’, which is instantiated. A second class attribute is ‘**tensor_factors**’, a list of ‘**TensorFactor’** objects.

#### Class methods:

The class contains **7 methods**:

‘**apply_operation**’ – applies an ‘Operation’ to one or multiple ‘Qubit’ objects within this quantum state.  
‘**eval**’ – returns a ‘TensorFactor’ representing the evaluated quantum state.  
‘**copy**’ – delivers a copied version of the current ‘QuantumState’.  
‘**measure**’ – measures a specific qubit index ‘i’ and returns the measurement result and the resulting ‘QuantumState’.  
‘**multi_measure**’ – performs multiple measurements on selected qubits and returns measurement outcomes and the corresponding post-measurement states.  
‘**add_qubit**’ – adds a new qubit to the current quantum state.  
‘**disentangle**’ – removes entanglement involving the qubit at index ‘**qb**’; optionally reports warnings.

#### Details and design decisions:

The class has an aggregation to ‘**TensorFactor**’ , because operations applied to the state can exist independently of the ‘**QuantumState**’ object itself.

### BufferedQuantumState

#### Class functionality:

#### ‘**BufferedQuantumState**’ acts as a buffered wrapper around a quantum-state simulator, batching operations, managing qubits, and synchronizing measurements and gate application across either a Qrisp or Stim backend.

#### Class constructor and attributes:

The class constructor receives an optional ‘**simulator**’ String, which is by default “qrisp”.

The class attributes are:

- ‘**buffer_qc: QuantumCircuit’** – this is the buffered quantum circuit that temporarily stores operations before they are applied to the simulator.
- ‘**quantum_state: QuantumState | stim.TableauSimulator**’ – this is the underlying quantum-state simulator backend used to evolve the quantum state.
- ‘**deallocated_qubits: List\[Qubit\]**’ – this list tracks qubits that have been deallocated and should be removed during buffer application.
- ‘simulator: String’ – this string specifies which simulation backend (‘qrisp’ or ‘stim’) is being used.
- ‘**qubit_to_index_dict: Map\[Qubit, Integer\]’** – this dictionary maps circuit-level qubit objects to their corresponding simulator-state indices.
- ‘**qubit_counter: int**’ – this counter assigns sequential indices to newly allocated qubits.
- ‘**gate_counts: Map\[String, Integer\]**’ – this dictionary tracks how many times each gate type has been executed or measured.

#### Class methods:

#### The class contains 8 methods:

####   
‘**BufferedQuantumState**’ – initializes the buffered quantum-state wrapper using either the ‘**qrisp**’ or ‘stim’ simulator backend.  
‘**add_qubit**’ – allocates a new qubit, registers it in the index map, and adds it to both the buffer and the underlying simulator.  
‘**append**’ – appends an ‘Operation’ or ‘Instruction’ to the buffer for later application to the quantum state.  
‘**apply_buffer**’ – applies all buffered operations to the quantum-state simulator and clears the buffer afterward.  
‘**measure**’ – measures a given qubit and returns the measurement result together with the updated ‘QuantumState’.  
‘**reset**’ – resets a qubit to the |0⟩ state by measuring and conditionally applying an X gate.  
‘**copy**’ – delivers a copied version of the current ‘BufferedQuantumState’, including mappings and internal state.  
‘**multi_measure**’ – performs multiple measurements on selected qubits and returns either sampled results or full probability distributions.

#### Details and design decisions:

The class has an aggregation to ‘**QuantumState**’ , because ‘**QuantumState**’ objects can exist outside the ‘**BufferedQuantumState**’ object itself. The ‘**QuantumCircuit**’ relationship is an aggregation, because the ‘**QuantumCircuit**’ object can exist by itself, independent of a ‘**BufferedQuantumState**’ object. The connection to ‘**Qubit**’ is a composition, because they don’t provide functionality without a context. This class does not inherit.

This concludes the ‘**QuantumManagement**’ diagram.

## Tensor

<img width="1281" height="1764" alt="Tensor" src="https://github.com/user-attachments/assets/2b27cab8-edce-4cd4-ad91-bf94ee5cb49a" />

### Information about classes and methods

The ‘**Tensor**’ diagram contains different array and tensor classes describing different mathematical structures, close to numpy arrays. Three major class emerge from this diagram: ‘**DummyBiArray**’, ‘**DenseBiArray**’ and ‘**SparseBiArray**’. The class ‘**TensorFactor**’ instantiates either one of these classes.

### BiArray

#### Class functionality:

The ‘**BiArray**’ class is a central class in the ‘**Tensor**’ diagram. It provides the blueprint for the different types of arrays. The class does only provide very little functionality and is almost negligible

#### Class attributes:

The class has two attributes: an tuple of multiple integers ‘**shape**’ and an integer size.

#### Class methods:

The class has one method: ‘**v_dot**’, which returns either a ‘**DummyBiArray**’, ‘**SparseBiArray**’, ‘**DenseBiArray**’. It is a tensor dot of two ‘**BiArray**’ objects.

#### Details and design decisions:

The class does not have a class constructor. Due to this the class was labelled as abstract, even though the class does not inherit from the ‘**ABC**’ class. This design decision was made because the subclasses inherit the ‘**BiArray**’ functionality and it does not provide any functionality on its own, as its methods are not static.

### DummyBiArray

#### Class functionality:

Out of the Qrisp sourcecode \[14\]:

“**This class is used to estimate the complexity of a contraction order. The contract method does not actually execute a contraction but only logs the estimated amount of floating point operations.**”

#### Class Constructor and Attributes:

The class constructor has 3 parameters. An optional ndarray ‘**data**’, an optional integer ‘**shape**’ and an integer ‘**sparsity**’, which is by default 1. The class attributes are:

- ‘**current_memory: ndarray**’ – this 1 ndarray tracks active memory usage and only has 1 entry. It is static.
- ‘**max_memory: ndarray**’ – this records the highest value of current_memory. It is static
- ‘**flops: ndarray**‘ – this tracks the computational cost. It is static.
- ‘**sparsity: int**‘ – this is the only attribute to define the properties of a specific ‘**DummyBiArray**’ object. It simulates the data density of the object (between 0 and 1)

#### Class methods:

The class contains 5 methods:

- **‘reshape’** – modifies the dimensions (shape) of the current array instance to match the provided target shape.
- **‘swapaxes’** – exchanges the positions of two specified axes within the array's shape tuple, effectively transposing those dimensions.
- **‘contract’** – simulates a tensor contraction with another array by calculating the resulting shape and sparsity, while simultaneously updating the global resource counters (FLOPs and memory usage).
- **‘copy’** – creates and returns a new ‘**DummyBiArray’** instance that duplicates the current array's shape.
- **‘reset_stat_counter’** – resets the shared global performance statistics (current_memory, max_memory, and flops) back to zero for all instances. The method is static

#### Details and design decisions:

The class inherits from ‘**BiArray**’. It has static attributes and methods, that are designed underlined.

### DenseBiArray

#### Class functionality:

From the Qrisp documentation \[14\]:

“**This class serves mainly as an interface to numpy arrays using the same methods as the SparseBiArray class this way the algorithm using these classes doesn't need to care about wether it's treating a sparse array or a dense array.**

**Furthermore, some multithreading techniques from the SparseBiArray class are deployed.**”

#### Class constructor and attributes:

The class receives 3 parameters, of which 2 are optional. ‘**array’** is a ndarray, ‘**sparsity**’ is an optional integer and ‘**shape**’ is an optional tuple of integers. The class attributes are:

#### ‘**data: ndarray’** – saves the array that has been called in the constructor.

#### ‘**dtype: numpy.dtype’** – the dtype of the data ndarray.

#### ‘**sparsity: float**’ – out of the Qrisp code \[14\]: “**If not given, estimate sparsity. In many situations the sparsity of a contraction result can be estimated (and then given to the constructor), so it is helpfull to track it.”**

#### ‘**index_bit_permutation: List&lt;Integer&gt;**’ – a list of integer indices based on the logarithm (base 2) of the objects size.

#### ‘**thread: Thread’** – this is a dynamically set attribute that means that the objects data is under construction.

#### Class methods:

The methods of ‘**DenseBiArray**’ are as follows:

- ‘**copy**’ – this method copies the ‘**DenseBiArray**’ object
- ‘**catch_up**’ – this method only works, when the object has a thread attribute. It joins the thread and depending on the time it took it will delete the thread attribute.
- ‘**reshape**’ – this method reshapes when the data is required for a contraction
- ‘**swapaxes**’ – this method swaps the two axes
- ‘**move_index_to_front**’ – “This method allows moving an index to the first position without changing the order of the remaining indices” \[14\]
- ‘**apply_swaps**’ – “**This method applies the index permutation generated too**” \[14\]
- ‘**ravel**’ – this method applies the reshape and the apply_swaps method on the object and returns it
- ‘**contract**’ – “**identify contraction axes, move to the front, transpose one matrix and then apply matrix multiplication**” \[14\]
- ‘**squared_norm**’ – “**Calculate the squared norm, ie. the sesquilinear scalar product of self with itself**” \[14\]
- ‘**vdot**’ – returns the dot product of two ‘**DenseBiArray**’ in form a ndarray
- ‘**exclude_linear_independence**’ – this method returns a “cheap” guess whether two inputs are linearly independent. \[14\]
- ‘**to_array**’ – this method simply return the ‘**DenseBiArray**’ as an ndarray
- ‘**to_sparse**’ – this method converts the object into a ‘**SparseBiArray**’ and returns it
- ‘**\__repr__**’ – this dunder method changes the representation of the object

#### Details and design decisions:

This class has many similarities with the ‘**SparseBiArray**’ class. It can be instantiated by the ‘**TensorFactor**’ class and inherits from ‘**BiArray**’. The object can have a thread but does not have a thread necessarily, thus it is marked with “**\[0..1\]**” to indicate the possibility of both.

### SparseBiArray

#### Class functionality:

From the Qrisp documentation \[14\]:

“**This SparseBiArray class provides a numpy-esque rank n tensor interface, which uses sparse matrix multiplication for tensor contraction. The fact that only powers of two are allowed for the size, allow efficient index manipulations, that permit faster construction and processing of said sparse matrices compared to for instance the rank n tensor interface of the "sparse" package.**”

#### Class constructor and attributes:

The class receives 3 parameters, of which 2 are optional. ‘**init_object**’ is either a ndarray an tuple of the form (ndarray, ndarray) or a scipy.sparse.coo_matrx. ‘**shape**’ is an optional tuple of integers. ‘**contraction_counter**’ is an optional integer, which is by default 0. The class attributes are:

- ‘**nz_indices: ndarray**’ – this ndarray defines the non-zero indices
- ‘**contraction_counter**’ – “**This attribute decides after how many contractions, there should be a check for duplicates and zero entries in the sparse matrix data**” \[14\]
- ‘**data: ndarray’** – saves the array that has been called in the constructor.
- ‘**\__dict_\_’** – this dictionary (map) saves the values of the ‘init_object’s dictionary. This attribute only exists, if the ‘init_object’ is a ‘**SparseBiArray**’
- ‘**sparsity: float**’ – out of the Qrisp code \[14\]: “**If not given, estimate sparsity. In many situations the sparsity of a contraction result can be estimated (and then given to the constructor), so it is helpfull to track it.”**
- ‘**index_bit_permutation: List&lt;Integer&gt;**’ – a list of integer indices based on the logarithm (base 2) of the objects size.
- ‘**dtype: numpy.dtype’** – the dtype of the data ndarray.
- ‘**thread: Thread’** – this is a dynamically set attribute that means that the objects data is under construction.

#### Class methods:

The methods of ‘**SparseBiArray**’ are as follows:

- ‘**copy**’ – this method copies the ‘**SparseBiArray**’ object
- ‘**catch_up**’ – this method only works, when the object has a thread attribute. It joins the thread and depending on the time it took it will delete the thread attribute.
- ‘**reshape**’ – this method reshapes when the data is required for a contraction
- ‘**swapaxes**’ – this method swaps the two axes
- ‘**apply_swaps**’ – “**This method applies the index permutation generated \[...\]**” \[14\]
- ‘**sum_duplicates**’ – “**This method sums duplicates ie. if an index appears twice in nz_indices the corresponding data entries are summed.**” \[14\]
- ‘**elim_zeros**’ – “**If after a contraction a new zero appeared, this entry does not need to tracked anymore. This method removes the zeros**” \[14\]
- ‘**build_sr_matrix**’ -  “**Builds up the sparse matrix in coo format. The coo format saves an array of row/column indices and the corresponding entries. Shape is the shape the sparse matrix should have**” \[14\]
- ‘**move_index_to_front**’ – “**This method allows moving an index to the first position without changing the order of the remaining indices**” \[14\]
- ‘**contract**’ – “**identify contraction axes, move to the front, transpose one matrix and then apply matrix multiplication**” \[14\]
- ‘**to_array**’ – this method simply returns the ‘**SparseBiArray’** as an ndarray
- ‘**ravel**’ – this method applies the reshape and the apply_swaps method on the object and returns it
- ‘**\__repr__**’ – this dunder method changes the representation of the object
- ‘**split**’ – “**This function allows to split the array into it's lower and upper half \[…\]”** \[14\]
- ‘**multi_measure**’ - This method performs a multi-index measurement by computing all non-zero measurement outcomes, their probabilities, and optionally the corresponding post-measurement collapsed sparse states.
- ‘**exclude_linear_independence**’ – this method returns a “cheap” guess whether two inputs are linearly independent. \[14\]
- ‘**squared_norm**’ – “**Calculate the squared norm, ie. the sesquilinear scalar product of self with itself**” \[14\]
- ‘**vdot**’ – returns the dot product of two ‘**SparseBiArray**’ in form a ndarray
- ‘**to_dense**’ – this method converts the object into a ‘**DenseBiArray’** and returns it.
- ‘**to_sparse**’ – this method returns the object.

#### Details and design decisions:

This class has many similarities with the ‘**DenseBiArray** class. It can be instantiated by the ‘**TensorFactor**’ class and inherits from ‘**BiArray**’. The object can have a thread and a ‘**\__dict__**’ but not necessarily, thus they are marked with “**\[0..1\]**” to indicate the possibility of both.

### TensorFactor

#### Class functionality:

The ‘**TensorFactor**’ class represents a factorized quantum state over a subset of qubits. The class is designed to minimize memory movement and copying, making it critical for efficient large-scale quantum simulation.

#### Class constructor and attributes:

The class constructor receives 2 parameters, of which 1 is optional. ‘**qubits**’ is described in the Qrisp source code as follows:  
<br/>“**This list contains a list of integers, which describe the current permutation of qubit indices inside this TensorFactor, i.e. swapping two elements of this list is the same as applying a swap gate. Using this structure is advantageous because applying matrices on specific qubit indices requires alot of swapping. Swapping the indices of an array is ressource costly because the array needs to be copied. As it turns out memory speed is a bottleneck.**” \[14\]

The second parameter is ‘**init_tensor_array**’, which is an optional ‘**BiArray**’ instance. IT could be either a ‘**DummyBiArray**’, a ‘**DenseBiArray**’ or a ‘**SparseBiArray**’. It provides the ‘**tensor_array**’ that is operated upon.

The class attributes are:  

- ‘**qubits: List&lt;Qubit&gt;**’ – this is has been described above
- ‘**n: int’** – this is the amount of qubits
- ‘**tensor_array: BiArray**’ – this is the ‘**BiArray**’ that is being operated on.
- ‘**index_init: ndarray**’ – represents an index into a sparse tensor, this is a static attribute
- ‘**data_init: ndarray**’ - represents the corresponding tensor index, this is a static attribute

#### Class methods:

The methods of ‘**TensorFactor**’ are as follows:

- ‘**copy**’ - this method copies the SparseBiArray object and returns a deep copy of the TensorFactor
- ‘**swap**’ - this method swaps two qubit indices and updates the underlying tensor accordingly
- ‘**apply_matrix**’ - this method applies a matrix to the specified qubits by reshaping and contracting the tensor-
- ‘**entangle**’ - this method entangles the current TensorFactor with another disjoint TensorFactor-
- ‘**measure**’ - this method measures a single qubit and returns outcome probabilities and resulting tensor factors
- ‘**unravel**’ - this method reorders the qubits into ascending order using axis swaps
- ‘**multi_measure**’ - this method measures multiple qubits and returns probabilities, tensor factors, and outcome indices
- ‘**disentangle**’ - this method attempts to separate a qubit from the tensor factor and returns independent factors when possible

#### Details and design decisions:

The ‘**TensorFactor**’ class has two static attributes, which are underscored. The class instantiates a ‘**tensor_array**’, which can be either a ‘**DummyBiArray**’, ‘**DenseBiArray**’ or a ‘**SparseBiArray**’. Therefore there are three aggregations.

  
This concludes the ‘**Tensor**’ diagram.

## QEnvironment and QPrimitive

<img width="2611" height="2464" alt="QEnvironment, QPrimitive" src="https://github.com/user-attachments/assets/f3a317c3-3a3d-4014-a99f-fb5d3b50ce3e" />

### Information about classes and methods

The ‘**Environment**’ diagram is named after the central class of the diagram. It unites the ‘**QuantumPrimitive**’ with its descendants, outlining the class hierarchy. Different implementations of ‘**QuantumEnvironments**’ can be found in this diagram.

### QuantumPrimitive

#### Class functionality:

This class provides a wrapper class to identify Qrisp primitives. It is on top of the class hierarchy of the ‘**Environment**’.

#### Class constructor and attributes:

The class constructor has one parameter that receives the ‘**name**’ as a string. The constructor is calling the parent constructor of the base class ‘**Primitive**’. The ‘**name**’ parameter is instantiated as ‘**qrisp_name**’.

#### Details and design decisions:

The class does not have methods. Even though it is stated in the description that it is on top of the class hierarchy, this only means the top of the Qrisp hierarchy part of this diagram. The top of this diagram is the ‘**Primitive**’ class, ‘**QuantumPrimitive**’ inherits from it.

### OperationPrimitive (not in 0.8)

#### Class functionality:

‘**OperationPrimitive**’ wraps a quantum operation object and exposes it as a ‘**QuantumPrimitive**’. This allows the operation to be used within a JAX-based quantum framework that distinguishes between abstract evaluation.

#### Class constructor and attributes:

The class constructor has one parameter that receives the operation, to be wrapped. The attribute is called ‘**op**’.

#### Class methods:

The class methods are:

- ‘**inverse**’ – this method returns a ‘**OperationPrimitive**’ with an inversed operation.
- ‘**control**’ – this method returns a ‘**OperationPrimitive**’ with a controlled operation.

#### Details and design decisions:

The class inherits from ‘**QuantumPrimitive**’. It has an aggregation to the Operation class, which is described in in the ‘**Operation**’ diagram.

### QuantumEnvironment

#### Class functionality:

As described in the source code \[14\]:

&nbsp;   “**QuantumEnvironments are blocks of code, that undergo some user-specified compilation process. They can be entered using the \`\`with\`\` statement**”

#### Class constructor and attributes:

The class constructor receives ‘**env_args**’, which can be any type of argument. It calls the parent constructor of ‘**QuantumPrimitive**’ with the name ‘**q_env**’. It also sets the ‘**multiple_results**’ attribute to true and defines a decorator function ‘**abstract_eval**’. Finally the ‘**env_args**’ parameter is getting instantiated. The class attributes are:

- ‘**deepest_environment: List\[QuantumEnvironment\]**’ – This attribute is static and describes the deepest environment
- ‘**env_args: List\[Object\]**’ – This attribute is a list of arguments to be used by the class
- ‘**env_qs: QuantumSession**’ – The ‘**QuantumSession**’ of the ‘**QuantumEnvironment**’
- ‘**original_data: List\[Instructions\]**’ – “**This list stores the original data of the quantum session tracked**” \[14\]
- ‘**env_data: List\[Instruction\]**’ – **“\[…\] which is the list of instructions, that have been appended in this environment. Note that child environments append themselves in this list upon exiting.” \[14\]**
- ‘**deallocated_qubits: List\[Qubit\]**‘ - „**This list stores the qubits that have been deallocated in this environment. This information is required because the need to be temporarily reallocated to prevent compilation errors at compile time.**” \[14\]
- ‘**temp_qubit_cache: Map\[Integer, Qubit\]**’ – A dictionary required for checking the tracing mode
- ‘**parent: QuantumEnvironment**’ – this is the deepest environment
- ‘**active_qs_list: List\[QuantumSession\]**’ – "**Acquire a list of all active quantum sessions**" \[14\]
- ‘**manual_allocation_management : bool**’ – "**Manual allocation management means that the compile method can process allocation and deallocation gates.**" \[14\]

#### Class methods:

The class methods are as follows:

- **'abstract_eval**' – this class is only internally and thus private, it evaluates an '**AbstractQuantumCircuit**' object. It is annotated with jax_rule, to indicate that the JAX framework is utilizing this method.
- '**start_dumping**'- "The methods to start the dumping process for this environment." \[14\]
- '**stop_dumping**' – this method ends the dumping process for this environment
- '**\__enter__**' – this dunder method is called as it enters the environment.
- '**\__exit__**' - this dunder method is called as it exits the environment.
- '**compile**' - "**This is the default compilation method. It simply compiles all subenvironments and the collected data to the session.\[…\]**" \[14\]
- '**jcompile**' – The method evaluates a JAX intermediate representation and writes the resulting values back into the compilation context

#### Details and design decisions:

The class is an environment and thus implements the dunder methods required for supplying the environment functionality, they are marked with ‘**&lt;<environment&gt;>**’. Furthermore this class uses the jax library, instantiating a method in the class constructor for utilization. The class has many associations of which 2 are aggregations: the ‘**parent**’ and the ‘**active_qs_list**’, as they exist outside the ‘**QuantumEnvironment**’. The other attributes are compositions as they only exist during the lifetime of a ‘**QuantumEnvironment**’ object. The diagram shows question marks at the '**\__exit__**' methods parameters, as these parameters are never used and thus not determinable. The class inherits from the '**QuantumPrimitive**' class and is the parent class of the following classes:

- CLControlEnvironment
- ConjugationEnvironment
- ControlEnvironment
- CustomControlEnvironment
- GateWrapEnvironment
- GMSEnvironment
- IterationEnvironment
- JIterationEnvironment
- ConditionEnvironment
- InversionEnvironment

### ClControlEnvironment

#### Class functionality:

As described in the source code \[14\]:

&nbsp;   “**The ‘ClControlEnvironment’ enables execution of quantum code conditioned on classical values. The environment works with similar semantics as the ‘ControlEnvironment’, implying this environment can also be entered using the ‘control’ keyword.**”

#### Class constructor and attributes:

The class constructor receives ‘**ctrl_bls’**, which is a list of bools. It also receives a ‘**ctrl_state**’ integer, which is -1 by default. Finally the constructor receives a bool ‘**invert**’, which is by default false, all of them get instantiated as class attributes.

#### Class methods:

The class methods are as follows:

- '**compile**' – This compile method calls the ‘**QuantumEnvironment**’ compile method only when the corresponding ‘**ctrl_bls**’ match the ‘**ctrl_state**’
- '**\__exit__**' - this dunder method is called as it exits the environment.
- '**jcompile**' – The method evaluates a JAX intermediate representation and writes the resulting values back into the compilation context

#### Details and design decisions:

The class is an environment and thus implements the dunder methods required for supplying the environment functionality, they are marked with ‘**&lt;<environment&gt;>**’. The class inherits from the '**QuantumEnvironment**’ class.

### qRange

#### Class functionality:

The ‘**qRange**’ class implements a reversible ‘**QuantumFloat**’ iterator, that works with integers. It implements a quantum-controlled version of Python’s ‘**range()**’ function.

#### Class constructor and attributes:

The class constructor for ‘**qRange**’ receives and instantiates a ‘**QuantumFloat**’ ‘**max_index_qf** and an optional bool ‘**create_index_qf**’, which is false by default.

The class attributes are:

- **index_qf: QuantumFloat** – this attribute functions as a quantum loop counter register and drives the iteration in a reversible and unitary way
- **quantum_condition: ClControlledEnvironment** – this environment conditionally executes the loop body based on the sign bit of the ‘**index_qf**’ register. It implements a reversible quantum loop condition
- **c_index: int** – this integer is a loop counter that track the current iteration index is is returned on each **\__next__** method call

#### Class methods:

The class methods are as follows:

- \__iter_\_(): qRange – this dunder method prepares the iterator object and returns it
- \__next_\_(): int – this dunder method implements the logic of the next step of the iterator

#### Details and design decisions:

The ‘**qRange**’ class has two dunder methods that are labelled as ‘**&lt;<iteration&gt;>**’. Furthermore the class holds a composition for the ‘**quantum_condition_env**‘ attribute.

### ConjugationEnvironment

#### Class functionality:

As described in the qrisp documentation \[25\]:

“**This** [**QuantumEnvironment**](https://www.qrisp.eu/reference/Quantum%20Environments/index.html#quantumenvironment) **can be used for perfoming conjugated operations. An arbitrary unitary  can be conjugated by another unitary  :**

**This structure appears in many quantum algorithms such as** [**Grover**](https://arxiv.org/abs/quant-ph/9605043)**,** [**Quantum backtracking**](https://arxiv.org/abs/1509.02374) **or** [**Fourier arithmetic**](https://arxiv.org/abs/quant-ph/0008033)**.**

**Using the ConjugationEnvironment not only helps to structure the code, but can also grant performance advantages.**

**This is because the controlled circuit of such a conjugation is can be realized by just controlling  instead of all three operations.**

**The ConjugationEnvironment can be called using the alias conjugate. Conjugate takes the conjugation function (in our example ) and returns a function that takes the arguments for the conjugation function and returns the corresponding ConjugationEnvironment. For more information consult the examples section.**”

#### Class constructor and attributes:

The class constructor receives a function ‘**conjugation_function’**, which is “**the function performing the operation V**” \[25\]. It also receives an iterable of objects ‘**args**’, which are “**the arguments for the conjugation function**” \[25\]. Furthermore it receives a mapping from a string to an object ‘**kwargs**’, for “**the keyword arguments for the conjugation function**” \[25\]. Also the constructor receives a bool ‘**allocation_management**’, which is by default true. All of them get instantiated as class attributes.  
<br/>The class has one more attribute that is set in the ‘**enter**’ method: ‘**conjugation_circ**’. This is a copy ‘**QuantumCircuit**’ of the ‘**env_qs**’ that is used for the conjugation.

#### Class methods:

The class methods are as follows:

- ‘**\__enter__**’ – This dunder method is called as it enters the environment. It mostly prepares data for the conjugation.
- '**\__exit__**' - this dunder method is called as it exits the environment. It performs the conjugation or performs an inversion if in tracing mode.
- ‘**perform_conjugation**’ – this is the logic of the conjugation.
- ‘**jcompile**’ - This method implements the JAX compilation logic
- ‘**compile**’ – This method implements the compilation logic

#### Details and design decisions:

The class is an environment and thus implements the dunder methods required for supplying the environment functionality, they are marked with ‘**&lt;<environment&gt;>**’. Furthermore this class uses the jax library. The method ‘**compile**’ uses a parameter ctrl, which is never used, so it has a ‘?’ type. The ‘**perform_conjugation**’ method uses the decorator ‘**@custom_control**’, it is labelled with ‘**&lt;<custom_control&gt;>**’. The class has an composition to the ‘**QuantumCircuit**’ class, since the circuit wouldn’t exist without the ‘**ConjugationEnvironment**’. The class inherits from the '**QuantumEnvironment**’ class.

### ControlEnvironment

#### Class functionality:

As described in the Qrisp Documentation of ‘**ControlEnvironment**’ \[26\]:

“**This class behaves similarly to ConditionEnvironment but instead of a function calculating a truth value, we supply a list of qubits. The environment’s content is then controlled on these qubits.**

**An alias for this QuantumEnvironment is “control”.**“

#### Class constructor and attributes:

The class constructor receives following parameters:

- ‘**ctrl_qubits: List\[Qubit\]**’ – this is the list of qubits on which to control the environments contents. \[26\]
- ‘**ctrl_state: int | String = -1**’ – “**The computational basis state which is supposed to activate the environment. Can be supplied as a bitstring or integer. The default is “1111..”.**” \[26\]
- ‘**ctrl_method: String = null**’ – this is the method being passed to the controlled Instruction in the compiler
- ‘**invert: bool = false**’ – this bool decides over control states

All parameters get instantiated as class attributes. Furthermore the remaining class attributes are:

- ‘**arg_qs: QuantumSession**’ – these are the merged sessions of the ‘**ctrl_qubits**’
- ‘**sub_condition_envs: List\[ ControlEnvironment | ConditionEnvironment\]**’ - This attrbute prevents redundant application of control gates by allowing the parent environment to distinguish between normal quantum gates and nested environments.
- ‘**condition_truth_value: Qubit**’ – this qubit represents if the ‘**ControlEnvironment**’ is active or true
- ‘**qbool: QuantumBool**’ – this is a ancilla qubit holding the environments condition truth value
- ‘**parent_cond_env: ControlEnvironment | ConditionEnvironment**’ – this attribute is needed to make nested control or condition blocks compile correctly and efficiently

#### Class methods:

The class methods are as follows:

- ‘**\__enter__**’ – This dunder method is called as it enters the environment. It mostly prepares data. It returns the ‘**condition_truth_table**’
- '**\__exit__**' - this dunder method is called as it exits the environment. It determines the tracing mode and then the parent environment
- ‘**compile**’ – This method implements the compilation logic
- ‘**jcompile**’ - This method implements the JAX compilation logic

#### Details and design decisions:

The class is an environment and thus implements the dunder methods required for supplying the environment functionality, they are marked with ‘**&lt;<environment&gt;>**’. The ‘**sub_condition_envs**’ and ‘**parent_cond_env**’ are in round brackets to imply that it can be either one of them and that the attribute doesn’t have to be of that specific type but can. The class has a composition to ‘**Qubit**’, because the ‘**ctrl_qubits**’ wouldn’t serve a purpose without a context, same goes for the ‘**QuantumBool**’ association and the ‘**sub_condition_envs**’ attribute. The ‘**QuantumSession**’ ‘**arg_qs**’, the ‘**parent_cond_env**’ and ‘**qbool**’ exist on their own, thus they are aggregations. The class inherits from ‘**QuantumEnvironment**’.

### CustomControlEnvironment

#### Class functionality:

The purpose of ‘**CustomControlEnvironment**’ is to rewrite all instructions in an environment into ‘**CustomControlOperation**’, controlled by a specific qubit. Most importantly this is happening without using standard controlled-gate synthesis.

#### Class constructor and attributes:

The class constructor has two parameters, of which only one is used: ‘**control_qb**’, it is instantiated as a Qubit. It is the control qubit that controls the operations.

#### Class methods:

The class methods are as follows:

- ‘**\__enter__**’ – This dunder method is called as it enters the environment. The method calls the parents ‘**\__enter__**’ method and merges the environment’s ‘**QuantumSession**’ with the ‘**control_qb**’s ‘**QuantumSession**’.
- ‘**compile**’ - This method implements the compilation logic

#### Details and design decisions:

The class is an environment and thus implements the dunder methods required for supplying the environment functionality, they are marked with ‘**&lt;<environment&gt;>**’. This method has an aggregation to the ‘Qubit’ class, because the Qubit is already preexisting to the ‘**CustomControlEnvironment**’. The class inherits from the ‘**QuantumEnvironment**’ class.

### GateWrapEnvironment

#### Class functionality:

As described in the Qrisp documentation:  
“**This environment allows to hide complexity in the circuit visualisation. Operations appended inside this environment are bundled into a single** [**Instruction**](https://www.qrisp.eu/reference/Circuit%20Manipulation/Instruction.html#instruction) **object.**

**The functionality of this** [**Quantum Environments**](https://www.qrisp.eu/reference/Quantum%20Environments/index.html#quantumenvironment) **can also be used with the** [**gate_wrap**](https://www.qrisp.eu/reference/generated/qrisp.gate_wrap.html#qrisp.gate_wrap) **decorator.**

**After compiling, the wrapped instruction can be retrieved using the .instruction attribute.**“ \[27\]

#### Class constructor and attributes:

The class constructor calls the parent constructor and instantiates the ‘**name**’ of the class as a String, by default null. It then sets the parents class attribute ‘**manual_allocation_management**‘ to true. The class has one more unique attribute: ‘**instruction**’, which is (obviously) an ‘**Instruction**’.

#### Class methods:

The class has a single method:  
‘**compile**’ – this method implements the compilation logic.

#### Details and design decisions:

The class has a single composition, the ‘instruction’. This instruction only exists during the lifetime of a ‘**GateWrapEnvironment**’ object. The class inherits from ‘**QuantumEnvironment**’.

### GMSEnvironment

#### Class functionality:

As described in the Qrisp documentation:

“**This environment provides a convenient interface for constructing quantum algorithms using the Ion-trap native GMS gates. GMS gates allow entangling more than 2 qubits in a single step and can therefore boost performance in many situations. For more information on GMS gates consult https://arxiv.org/abs/quant-ph/9810040. The techniques for converting the circuits presented to this environment are mostly based on** [**https://ieeexplore.ieee.org/document/9815035**](https://ieeexplore.ieee.org/document/9815035)**. This environment allows to code blocks of phase-only gates as we are used to but compiles these blocks to GMS gates.**” \[28\]

#### Class methods:

The class has only one method:

‘**compile**’ – this method implements the compilation logic of the ‘**GMSEnvironment**’.

#### Details and design decisions:

This class has no unique attributes and inherits from the ‘**QuantumEnvironment**’.

### IterationEnvironment

#### Class functionality:

As described in the Qrisp documentation:  
<br/>“**This QuantumEnvironment can be used for reducing bottlenecks in compilation time. Many algorithms such as Grover or QPE require repeated execution of the same quantum circuit. When scaling up complex algorithms that perform a lot of non-trivial logic many iterations can significantly slow down the compilation speed. The IterationEnvironment remedies this flaw by recording the circuit of a single iteration and then duplicating the instructions the required amount of times.**

**Another bottleneck that can appear is the** [**compile**](https://www.qrisp.eu/reference/Core/generated/qrisp.QuantumSession.compile.html#qrisp.QuantumSession.compile) **method as the qubit allocation algorithm can also scale bad for really large algorithms. For this problem the IterationEnvironment exposes the precompile keyword. Setting this keyword to True will perform the Qubit allocation algorithm on the QuantumEnvironments content and then (if necessary) allocate another** [**QuantumVariable**](https://www.qrisp.eu/reference/Core/QuantumVariable.html#quantumvariable) **to accomodate the workspace qubits of the compilation result. This way there is only a single (de)allocation per IterationEnvironment.**“ \[29\]

#### Class constructor and attributes:

The class constructor receives a ‘**QuantumSession**’ ‘**qs**’, an integer ‘**iteration_amount**’ and a bool ‘**precompile**’, which is by default false. ‘**iteration_amount**’ and ‘**precompile**’ get instantiated as class attributes. Furthermore there is one class attribute ‘**initial_qvs**’, which is a the set of list of ‘**QuantumVariables**’. It is essentially the list of unique ‘**QuantumVariables**’ if the ‘**qs**’ ‘**QuantumSession**’.

#### Class methods:

The class methods are as follows:

- ‘**\__enter__**’ – this dunder method gets called when the code enters the ‘**IterationEnvironment**’. The method prepares the ‘**inital_qvs**’ parameter and calls the parent ‘**\__enter__**’ method
- ‘**\__exit__**’ – this dunder method gets called when the code exists the ‘**IterationEnvironment**’
- ‘**compile**’ – this method implements the compilation logic

#### Details and design decisions:

The class is an environment and thus implements the dunder methods required for supplying the environment functionality, they are marked with ‘**&lt;<environment&gt;>**’. The class has a composition to ‘**QuantumVariable**’, because it only exists with an object of ‘I**terationEnvironment**’. The class inherits from ‘**QuantumEnvironment**’.

### JIterationEnvironment

#### Class functionality:

The class only has the purpose of running a ‘**iteration_env_evaluator**’ function, which is defined in the ‘**jiteration_environment.py**’ class.

The idea is described in the source code \[14\]:

“**The idea behind this equation compiler is the following: The jrange feature executes 2 iterations of the loop to capture the loop body in an QuantumEnvironment. We need 2 iterations to determine which inputs are updated each iteration and which inputs stay the same.**”

#### Class methods:

As stated above, the class only has only one method ‘**jcompile**’, which executes the ‘**Iteration_env_evaluator**’.

#### Details and design decisions:

This class inherits from the class ‘**QuantumEnvironment**’. The types of the map couldn’t be determined.

### JRangeIterator

#### Class functionality:

This class implements the logic, that is called in the function Jrange. The use is described in the source code \[14\]:  
<br/>„**Performs a loop with a dynamic bound. Similar to the Python native range this iterator can receive multiple arguments. If it receives just one, this value is interpreted as the stop value and the start value is assumed to be 0. Two arguments represent start and stop value, whereas three represent start, stop and step.**“

#### Class constructor and attributes:

The class constructor receives a list of arguments, which can be of any type. The constructor instantiates the attributes ‘**start**’, ‘**stop**’ and ‘**step**’ depending on the count of arguments, if they get instantiated they are arrays of the type integer. The attributes of the class are as following:

- ‘**iteration: int**’ – this is the iteration index, when it reaches 3 the Iterator ends
- ‘**loop_index: Array&lt;Integer&gt;**’ – this the loop iteration index tracer
- ‘**iter_env: JIterationEnvironment**’ - This is the ‘**JIterationEnvironment**’ in which the iteration logic happens
- ‘**iter_1_qvs: List&lt;QuantumVariable&gt;**’- The ‘**QuantumVariables**’ of the ‘**TracingQuantumSession**’
- ‘**iter_2_qvs: List&lt;QuantumVariable&gt;**’ – A second list of ‘**QuantumVariables**’ of the ‘**TracingQuantumSession**’

#### Class methods:

The class methods are as follows:

- ‘\__**iter_\_: JRangeIterator**’ – This dunder method makes the object iterable and return an iterator object
- ‘**\__next_\_: Array&lt;Integer&gt;**’ – this dunder method produces the next value in the iterator

#### Details and design decisions:

The ‘**JRangeIterator**’ class has a composition to ‘**JIterationEnvironment**’, as the environment only exists during the lifetime of a ‘**JRangeIterator**’ object. It also has a composition to QuantumVariable, for the same reasons.

### ConditionEnvironment

#### Class functionality:

As described in the Qrisp documentation:  
<br/>“**This class enables the usage of _if_\-conditionals as we are used to from classical programming**” \[30\]

#### Class constructor and attributes:

The class constructor has 3 parameters: a callable function ‘**cond_eval_function**’, a list of objects ‘**args**’ and a map ‘**kwargs**’ of keyword arguments for ‘**cond_eval_function**’ \[30\]. The class instantiates all the parameters and merges the ‘**args**’ into a ‘**QuantumSession**’ ‘**arg_qs**’ and the ‘**manual_allocation_management**’ is set to true. The class attributes, excluding previously listed ones, are:

- ‘**sub_condition_envs: List&lt;ContrlEnvironment | ConditionEnvironment&gt;**’ - This attribute is used for a list that will contain the qubits holding the truth values of the conditional/control environments within this environment. \[30\]
- ‘**qbool: QuantumBool**’ - this is a ancilla qubit holding the environments condition truth value
- ‘**condition_truth_value: Qubit**’ – this qubit represents if the ‘**ConditionEnvironment**’ is active or true
- ‘**parent_cond_evn: ControlEnvironment | ConditionEnvironment**’ - this attribute is needed to make nested control or condition blocks compile correctly and efficiently

#### Class methods:

The class methods are as follows:

- ‘**\__enter__**’ – This dunder method is called as the ‘**ConditionEnvironment**’ is entered
- ‘**\__exit__**’ – This dunder method is called as the ‘**ConditionEnvironment**’ is exited
- ‘**compile**’ – This method implements the compilation logic

#### Details and design decisions:

The class is an environment and thus implements the dunder methods required for supplying the environment functionality, they are marked with ‘**&lt;<environment&gt;>**’. The ‘**sub_condition_envs**’ and ‘**parent_cond_env**’ are in round brackets to imply that it can be either one of them and that the attribute doesn’t have to be of that specific type but can. The class has a composition to ‘**Qubit**’, because the ‘**ctrl_qubits**’ wouldn’t serve a purpose without a context, same goes for the ‘**QuantumBool**’ association and the ‘**sub_condition_envs**’ attribute. The ‘**QuantumSession**’ ‘**arg_qs**’, the ‘**parent_cond_env**’ and ‘**qbool**’ exist on their own, thus they are aggregations. The class inherits from ‘**QuantumEnvironment**’.

### InversionEnvironment

#### Class functionality:

As described in the Qrisp documentation:  
“**This QuantumEnvironment can be used to invert (i.e. “dagger”) a block of operations. An alias for this is invert.**” \[31\]

#### Class methods:

The class methods are as follows:

- ‘**\__enter__**’ – This dunder method is called as the ‘**InversionEnvironment**’ is entered
- ‘**compile**’ – This method implements the compilation logic
- ‘**jcompile**’ - This method implements the JAX compilation logic

#### Details and design decisions:

The class is an environment and thus implements the dunder methods required for supplying the environment functionality, they are marked with ‘**&lt;<environment&gt;>**’. It does not implement a constructor or any unique attributes. The class inherits from ‘**QuantumEnvironment**’.

This concludes the QEnvironment and QPrimitive class diagram.

## QuantumVariables

<img width="1251" height="3024" alt="QuantumVariables" src="https://github.com/user-attachments/assets/da79332c-c406-4a1c-bc02-a6311dba3531" />
![QuantumVariables Diagram](documentation/class_diagrams/QuantumVariables.png)

### Information about classes and methods

The ‘**QuantumVariables**’ diagram is named after the central class of the diagram. It unites the different Quantum Variables with its descendants, outlining the class hierarchy. Different implementations of ‘**QuantumVariable**’ can be found in this diagram.

### QuantumVariable

#### Class functionality:

As described in the Qrisp Documentation \[32\]:

“**The QuantumVariable is the quantum equivalent of a regular variable in classical programming languages. All** [**quantum types**](https://www.qrisp.eu/reference/Quantum%20Types/index.html#quantumtypes) **inherit from this class. The QuantumVariable allows many automizations and quality of life improvements such as hidden qubit management, de/encoding to human readable labels or typing.**”

#### Class constructor and attributes:

The class constructor has 3 parameters: an integer that tracks the amount of qubits the ‘**QuantumVariable**’ object holds named ‘**cond_eval_function**’ \[32\], a ‘**QuantumSession**’ named ‘**qs**’, where the ‘**QuantumVariable**’ is registered and a string ‘**name**’, which uniquely identifies the ‘**QuantumVariable**’. The class attributes, excluding previously listed ones, are:

- ‘**creation_counter: ndarray**’ - This attribute is a global (static) counter that increases with each created ‘**QuantumVariable**’ instance.
- ‘**live_qvs: List&lt;QuantumVariable&gt;** - this static attribute tracks all currently alive ‘**QuantumVariable**’ objects.
- ‘**name_tracker: Map&lt;String, Integer&gt;**’ – this attribute ensures globally unique names across all ‘**QuantumVariable**’ objects.
- ‘**qubit_cache: Map&lt;Object, Qubit&gt;’** – this attribute caches qubit objects during the JAX tracing mode
- ‘**reg: List&lt;Qubit&gt;**’ - this attribute stores the qubits backing the variable
- ‘**traced_attributes: List&lt;Object&gt;**‘ – this attribute declares which attributes should be tracked during the JAX tracing
- ‘**user_given_name: bool**‘ – this attribute indicates whether the name was explicitly supplied by the user
- ‘**creation_time: Time’** - this attribute provides a stable hash identity for the ‘**QuantumVariable**’ object, in form of a time object

#### Class methods:

Many of the methods of this class are dunder methods. In the following the dunder methods will be listed separated from the non-dunder methods.

The dunder methods are as follows:

- **‘\__or_\_’** – Implements a bitwise OR–like quantum operation between two ‘**QuantumVariable**’, returning a new variable holding the result.
- **‘\__and__** ‘– Implements a bitwise AND–like quantum operation between two ‘**QuantumVariable**’, returning a new variable holding the result.
- **‘\__xor_\_’** – Implements a bitwise XOR–like quantum operation between two ‘**QuantumVariable**’, returning a new variable holding the result.
- **‘\__eq_\_’** – Creates a quantum equality comparison between two ‘**QuantumVariable**’, returning a ‘**QuantumBool**’.
- **‘\__ne_\_’** – Creates a quantum inequality comparison between two ‘**QuantumVariable**’, returning a ‘**QuantumBool**’.
- **‘\__hash_\_’** – Returns a stable hash based on the variable’s creation time, allowing use in hashed Python containers.
- **‘\__lshift_\_’** – Injects this ‘**QuantumVariable**’ as the target argument of a quantum function via function redirection.
- **‘\__del_\_’** – Removes the variable from the global live-variable registry upon garbage collection.
- **‘\__len_\_’** – Returns the number of qubits contained in the ‘**QuantumVariable**’.
- **‘\__getitem_\_’** – Returns the qubit (or qubit slice) at the given index from the variable’s register.
- **‘\__setitem_\_’** – Encodes a value, state dictionary, or another ‘**QuantumVariable**’ into this variable using slice assignment.
- **‘\__str_\_’** – Returns a string representation of the variable’s measurement results (or symbolic form in tracing mode).
- **‘\__repr_\_’** – Returns a concise developer-oriented representation including the variable type and name.
- **‘\__iter_\_’ –** Enables iteration over the qubits of a statically sized ‘**QuantumVariable**’.

The non-dunder methods are as follows:

- **‘delete’** – Deletes the ‘**QuantumVariable**’ and releases its qubits, optionally verifying their state and enabling recomputation.
- ‘**app_phase_function’** – Applies a classical phase function to all basis states of the ‘**QuantumVariable**’.
- ‘**append’** – Appends a ‘**Operation**’ acting on this variable to the active ‘**QuantumSession**’.
- ‘**custom’** – Creates a ‘**QuantumVariable**’ with user-defined measurement labels and optional decoding logic.
- ‘**decoder’** – Converts a measured integer outcome into a human-readable label.
- ‘**is_deleted’** – Checks whether the ‘**QuantumVariable**’ has already been deallocated.
- ‘**duplicate’** – Creates a new ‘**QuantumVariable**’ of the same type and size, optionally initializing it.
- ‘**encode’** – Initializes the ‘**QuantumVariable**’ into a specific computational basis state.
- ‘**encoder**’– Encodes a human-readable value into its corresponding integer representation.
- ‘**ensure_reg’** – Returns the underlying qubit register, ensuring it is initialized.
- ‘**extend’** – Extends the quantum variable by adding additional qubits.
- ‘**get_measurement’** – Executes circuit compilation and measurement and returns the resulting outcome statistics.
- ‘**get_unique_name’** – Generates a globally unique name for the ‘**QuantumVariable**’.
- ‘**init_from’** – Initializes the ‘**QuantumVariable**’ coherently from another ‘**QuantumVariable’**.
- ‘**init_state’** – Initializes the ‘**QuantumVariable**’ into an arbitrary quantum state.
- ‘**jdecoder’** – Returns the raw measurement result without label decoding.
- ‘**measure’** – Measures the ‘**QuantumVariable**’ and returns the decoded result.
- ‘**most_likely’** – Returns the most probable measurement outcome of the ‘**QuantumVariable**’.
- ‘**reduce’** – Removes selected qubits from the ‘**QuantumVariable**’ and deallocates them.
- ‘**template’** – Returns a template representation of the ‘**QuantumVariable**’ for symbolic execution
- ‘**uncompute’** – Performs automatic uncomputation of the ‘**QuantumVariable**’

#### Details and design decisions:

The ‘**QuantumVariable**’ class contains static attributes and methods (better known as class methods and global attributes in python), which are underscored. The class also contains many dunder methods, which are divided into multiple categories:  
&lt;<operation&gt;>: methods that alter the way Qrisp uses operations such as OR, which typically return a bool or a new object of its kind

&lt;<indexing&gt;>: methods that operate on containers and collection

&lt;<representation&gt;>: methods that alter the way Qrisp represents objects

The class is the parent class of the following classes:

- ‘**QuantumBool**’
- ‘**QuantumColor**’
- ‘**CustomQuantumVariable**’
- ‘**QuantumChar**’
- ‘**QuantumFloat**’
- ‘**OHQInt**’

### QuantumBool

#### Class functionality:

The ‘**QuantumBool**’ class is described in the official Qrisp documentation \[33\]:

“**QuantumBools are the quantum type, which represents boolean truth values. They are the return type of comparison operators like the equality ==.**

**Apart from their behavior as a QuantumVariable, they can also be treated like** [**ControlEnvironments**](https://www.qrisp.eu/reference/Quantum%20Environments/ControlEnvironment.html#controlenvironment)**.**”

#### Class constructor and attributes:

The class constructor optionally receives two parameters:

- **qs: QuantumSession** \- this ‘**QuantumSession**’ is optionally used to instantiate the parent class constructor
- **name: String** – this string is optionally used to instantiate the parent class constructor

The class attribute are:

- **env: ClControlEnvironment | ControlEnvironment** – this attribute is instantiated in the \__enter__ method. ‘**QuantumBool**’ objects can be used as environments.
- **qfloat_comparison: bool** - this bool is instantiated as false. It is unclear when this attribute is used.
- **size**: int – this attribute is actually a method with the property decorator, making it an immutable size attribute, constantly being 1

#### Class methods:

Many of the methods of this class are dunder methods. In the following the dunder methods will be listed separated from the non-dunder methods.

The dunder methods are as follows:

- ‘**\__and__**’ – Implements quantum logical AND using a multi-controlled X (mcx) gate and returns a new ‘**QuantumBool**’
- **‘\__or__**’ – Implements quantum logical OR via De Morgan-style construction using mcx and x gates, returning a new ‘**QuantumBool**’
- ‘**\__xor__**’ – Implements quantum logical XOR using controlled-X (cx) gates and returns a new ‘**QuantumBool**’
- ‘**\__invert__**’ – Implements quantum logical NOT by copying the qubit via cx and flipping the result, returning a new inverted ‘**QuantumBool**’
- ‘**\__enter__**’ – This method is called by the ‘**with**’ statement and enters a quantum control environment controlled by the first qubit
- ‘**\__exit__**’ – Exits the control environment and automatically uncomputes the ‘**QuantumBool**’
- ‘**\__bool__**’ – This prevents conversion to classical bools
- ‘**\__len__**’ – This method returns the length of the ‘**QuantumBool**’ which is always 1

The non-dunder methods are as follows:

- ‘**encoder**’ – Converts a classical bool or integer value into its encoded integer representation for the quantum register
- ‘**decoder**’ – Converts a measured integer value back into a classical bool (or a JAX bool array in tracing mode)
- ‘**flip**’ – This method flips the truth value of a ‘**QuantumBool**’ object
- ‘**jdecoder**’ – Returns a JAX bool array representation of a decoded measurement result

#### Details and design decisions:

This class has multiple dunder methods and can be used as an environment. The dunder methods are labelled with ‘**&lt;<&gt;>**’ notation. Furthermore the class has a ‘**ControlEnvironment**’ or ‘**ClControlEnvironment**’ composition (the ‘**env**’ attribute can be either). The class inherits from the ‘**QuantumVariable**’ class.

### QuantumColor

#### Class functionality:

The ‘**QuantumBool**’ class is described in the code of its implementation \[34\]:

“The QuantumColor is a custom QuantumVariable implemented with tackling the Max-k-Colorable-Subgraph problem and other coloring optimization problems in mind. It provides flexibility in choosing encoding methods and leverages efficient data structures like QuantumArrays to enhance computational performance.

&nbsp;The QuantumColor class takes as input a list of colors and a flag indicating the preferred encoding method - binary or one-hot encoding. The choice of encoding method has implications for how colors are represented in the quantum computation.

In binary encoding, each color is represented by a unique binary number. For instance, if there are four colors, Red, Green, Blue, and Yellow, they can be represented, for example, as \[0,0\], \[0,1\], \[1,0\], and \[1,1\] respectively.

In contrast, one-hot encoding represents each color as an array where only one element is 1 and the rest are 0. Using the same four-color example, red can be represented as \[1,0,0,0\], green as \[0,1,0,0\], blue as \[0,0,1,0\], and yellow as \[0,0,0,1\].

Another key feature of the QuantumColor class is its use of QuantumArrays. QuantumArrays are data structures designed for efficient quantum computation. They allow for compact representation and manipulation of quantum states and operators.”

#### Class constructor:

The class constructor receives two parameters, which get instantiated:

- **list_of_colors: List&lt;Integer&gt; -** “The list of colors to be used in the coloring problem instance” \[34\]
- **one_hot_enc: bool** – “The flag to indicate whether to use one-hot encoding. If False, binary encoding is used. Default is True.“ \[34\]

#### Class methods:

The class has one method ‘**decoder**’, which returns the decoded color, if existing.

#### Details and design decisions:

The class inherits from the ‘**QuantumVariable**’ class.

### CustomQuantumVariable

#### Class functionality:

This class is embedded in a function ‘**custom_qv**’ that can be found in the ‘**utility.py**’ file. The class provides a decoder function to return a specified label.

#### Class constructor:

The class constructor receives two parameters:

- **qs: QuantumSession** – this parameter is used to instantiate the parent constructor
- **name: String** – this parameter is used to instantiate the parent constructor

#### Class methods:

The only class is the decoder class, that returns a label.

#### Details and design decisions:

The class is within a function of the utility.py file. It inherits from the ‘**QuantumVariable**’ class.

### QuantumChar

#### Class functionality:

The ‘**QuantumChar**’ class is described in the code of its implementation \[34\]:

“**A QuantumVariable which represents characters. By default, the QuantumChar is initialized in NISQ mode, meaning that instead of 256 characters it can only hold 32, saving almost 40% in qubit cost**.”

#### Class constructor and attributes:

The class constructor receives three parameters:

- **qs: QuantumSession** – this parameter is used for the parent constructor and is by default null
- **name: String** - this parameter is used for the parent constructor and is by default null
- **nisq_char: bool** – this parameter is instantiated by default as true and marks whether the ‘**QuantumChar**’ is initialized in NISQ mode

#### Class methods:

The class has a single method decoder, that returns the according char to an integer.

#### Details and design decisions:

The class inherits from the parent class ‘**QuantumVariable**’.

### QuantumFloat

#### Class functionality:

As described in the official Qrisp documentation \[35\]:

“**This subclass of** [**QuantumVariable**](https://www.qrisp.eu/reference/Core/QuantumVariable.html#quantumvariable) **can represent floating point numbers (signed and unsigned) up to an arbitrary precision.**

**The technical details of the employed arithmetic can be found in this** [**article**](https://ieeexplore.ieee.org/document/9815035)**.**”

#### Class constructor and attributes:

The class receives 5 parameters:

- **‘msize: int’** – The amount of qubits the ‘**QuantumFloat**’ holds. The size depends on the sign of the ‘**QuantumFloat**’. It becomes instantiated by a method with the ‘**@attribute**’ decorator, converting the method into an attribute.
- **exponent: int** – This integer determines the precision and value range of the ‘**QuantumFloat**’. It is by default 0 and becomes instantiated.
- **qs: QuantumSession –** This ‘**QuantumSession**’ is the session in which the ‘**QuantumFloat**’ gets embedded in. This parameter is used for the parent constructor.
- **name: String** – “A name which uniquely identifies the QuantumVariable. If ended with a \*, name is allowed to be updated if a naming collision arises. By default, Qrisp will try to infer the name of the Python variable - otherwise a generic name is given“ \[35\]. It is by default null and is used in the parent constructor.
- **Signed: bool** – this bool determines if the ‘**QuantumFloat**’ is able to represent negative integers. It is by default false and becomes instantiated.

The class attributes are:

- **static_attributes: List&lt;String&gt;** \- This attribute defines object attributes that are treated as constant for JAX-Tracing.
- **mshape**: (int, int) – This attribute describes the significance range of the mantissa in powers of 2

#### Class methods:

The class has many dunder methods that alter the functionality python uses arithmetic, representation and other operations on a ‘**QuantumFloat**’ object. In the following there is differentiation in dunder methods and standard methods:

Dunder methods:

- ‘**\__add__**’ – this dunder method changes the logic of the addition operation (+) for ‘**QuantumFloat**’. It enables quantum addition between two ‘**QuantumFloat**’ objects or between a ‘**QuantumFloat**’ and a classical number.
- **‘\__sub__**’ – this dunder method changes the logic of the subtraction operation (-). It performs quantum subtraction between two ‘**QuantumFloat**’ objects or between a ‘**QuantumFloat**’ and a classical value.
- ‘**\__mul__**’ – this dunder method changes the logic of the multiplication operation (\*). It allows multiplication between two ‘**QuantumFloat**’ objects or between a ‘**QuantumFloat**’ and an integer.
- **‘\__truediv__**’ – this dunder method changes the logic of the division operation (/). It performs quantum division using the internal quantum division algorithm.
- ‘**\__floordiv__**’ – this dunder method changes the logic of the floor division operation (//). It performs integer division for unsigned ‘**QuantumFloat**’ values.
- **‘\__pow__**’ – this dunder method changes the logic of the power operation ()\*\*. It enables exponentiation of a ‘**QuantumFloat**’, including inversion when the exponent is -1.
- ‘**\__radd__**’ – this dunder method implements right-side addition so that addition works when a ‘**QuantumFloat**’ appears on the right side of the + operator.
- **‘\__rmul__**’ – this dunder method implements right-side multiplication so multiplication works when a ‘**QuantumFloat**’ appears on the right side of \*.
- ‘**\__rsub__**’ – this dunder method implements right-side subtraction, allowing expressions where the ‘**QuantumFloat**’ appears on the right side of -.

- ‘**\__iadd__**’ – this dunder method changes the logic of the in-place addition operation (+=). It modifies the current ‘**QuantumFloat**’ directly instead of creating a new one.
- ‘**\__isub__**’ – this dunder method changes the logic of the in-place subtraction operation (-=). It subtracts a value directly from the existing ‘**QuantumFloat**’.
- ‘**\__imul__**’ – this dunder method changes the logic of the in-place multiplication operation (\*=). It multiplies the ‘**QuantumFloat**’ by a classical value directly in the same register.
- ‘**\__ilshift__**’ – this dunder method changes the logic of the left bit shift operation (<<=). It increases the exponent of the ‘**QuantumFloat**’.
- ‘**\__irshift__**’ – this dunder method changes the logic of the right bit shift operation (>>=). It decreases the exponent of the ‘**QuantumFloat**’.
- ‘**\__lt__**’ – this dunder method changes the logic of the less-than comparison (<) between ‘**QuantumFloat**’ values or classical numbers and returns a ‘**QuantumBool**’.
- ‘**\__gt__**’ – this dunder method changes the logic of the greater-than comparison (>) and returns a ‘**QuantumBool’**.
- ‘**\__le__**’ – this dunder method changes the logic of the less-than-or-equal comparison (<=).
- ‘**\__ge__**’ – this dunder method changes the logic of the greater-than-or-equal comparison (>=).
- **‘\__eq__**’ – this dunder method changes the logic of the equality comparison (==) between ‘**QuantumFloat**’ objects or classical values and returns a ‘**QuantumBool**’.
- ‘**\__ne__**’ – this dunder method changes the logic of the inequality comparison (!=).
- **‘\__hash__**’ – this dunder method defines the hash value of the object, allowing ‘**QuantumFloat**’ instances to be used in hashed data structures such as dictionaries or sets.

Normal methods:

- ‘**decoder**’ – this method converts a basis state index into the classical number represented by the **‘QuantumFloat’**. For signed numbers it applies the signed integer isomorphism and then scales the result by the exponent.
- ‘**jdecoder’** – this method provides a JAX-compatible version of the decoder, returning the decoded value during tracing or JIT execution.
- ‘**encoder**’ – this method converts a classical numeric value into the integer basis state index used internally by the ‘**QuantumFloat**’ representation.
- ‘**sb_poly**’ – Described in the code \[34\]: ‘**Returns the semi-boolean polynomial of this ‘QuantumFloat’ where ‘m’ specifies the image extension parameter.**’
- ‘**encode**’ – this method initializes the ‘**QuantumFloat**’ with a given classical value. If rounding is enabled, the value is first rounded to the closest representable number before encoding.
- ‘**exp_shift**’ – described in the code \[34\]: ‘**Performs an internal bit shift. Note that this method doesn't cost any quantum gates. \[…\]**‘
- ‘**add_sign**’ – described in the code \[34\]: ‘**Turns an unsigned QuantumFloat into its signed version.**’
- ‘**sign**’ – described in the code \[34\]: ‘R**eturns the sign qubit. This qubit is in state |1> if the QuantumFloat holds a negative value and in state |0> otherwise.**’
- ’**init_from**’ – this method initializes the ‘**QuantumFloat**’ with the value stored in another ‘**QuantumFloat**’, copying the encoded state between registers while checking for overflow or rounding issues.
- ‘**incr**’ – this method increments the ‘**QuantumFloat**’ object depending on the exponent or a given value x using a quantum increment operation.
- ‘**significant**’ – described in the code \[34\]: ‘**Returns the qubit with significance k**’
- ‘**truncate**’ – described in the code \[34\]: ‘**Receives a regular float and returns the float that is closest to the input but can still be encoded.**’
- ‘**get_ev**’ – described in the code \[34\]: ‘**Retrieves the expectation value of self.**
- ‘**quantum_bit_shift**’ – described in the code \[34\]: ‘**Performs a bit shift in the quantum device. While ‘exp_shift’ performs a bit shift in the compiler (thus costing no quantum gates) this method performs the bitshift on the hardware. This has the advantage, that it can be controlled if called within a ‘ControlEnvironment’ and furthermore admits bit shifts based on the state of a ‘QuantumFloat’**.

#### _Details and design decisions:_

This class has many dunder methods, which also have the ’**@gate_wrap**’ annotation. For these methods the &lt;<&gt;> notation holds multiple terms to describe the behavior. The class has two methods ‘**msize**’ and ‘**mshape’** that are declared with the ‘**@property**’ declaration. These attributes are shown in the diagram as normal attributes, though they are methods that implement a special logic for the attributes. ‘**QuantumFloat**’ inherits from the parent class ‘**QuantumVariable**’.

### OHQInt

#### Class functionality:

‘**OHQInt**’ is a specialized quantum integer type used internally for optimized high-level quantum arithmetic

#### Class methods:

The class has the following methods:

- ‘**decoder**’ – this method takes an integer i and checks if it is to the power of two. If yes it will return the log of base 2 of the integer as a integer, otherwise it will return the integer -3.
- ‘**\__eq__**’ – this dunder method changes the == operation for ‘**OHQInt**’ objects and returns a ‘**QuantumBool**’ that is controlled via CNOT with the specified Qubit ‘**other**’. (in case other is not a int, the method raises an exception)
- ‘**\__hash__**’ – this method is a copy of the ‘**hash**’ of the parent class ‘**QuantumVariable**’
- ‘**is_even**’ – this method returns a ‘**QuantumBool**’ that is controlled via CNOT and the even Qubits from the ‘**OHQInt**’ object.
- ‘i**s_odd**’ – this method returns a ‘**QuantumBool**’ that is controlled via CNOT and the odd Qubits from the ‘**OHQInt**’ object.
- ‘**\__lt__**’ – this method returns a ‘**QuantumBool**’ that is controlled via CNOT and the Qubits of the ‘**OHQInt**’ that have a smaller order than the specified ‘**other**’ integer. (If ‘**other**’ is not a integer the method raises a exception)

#### Details and design decisions:

This class does not have unique attributes or a constructor. It has dunder methods that alter the behavior of representations and operations on the object. They are noted with the &lt;<&gt;> notation. The class inherits from the parent class ‘**QuantumVariable**’.

### QuantumArray

#### Class functionality:

As described in the official Qrisp documentation \[36\]:

“This class allows the convenient management of multiple ‘**QuantumVariable**’ objects of one type. Inspired by the well known numpy ndarray, the ‘**QuantumArray**’ supports many convenient array manipulation methods.”

#### Class constructor and attributes:

The ‘**QuantumArray**’ class constructor has 3 parameters:

- ‘**qtype: QuantumVariable**’ – this parameter is central to this class and becomes instantiated. It needs to be defined inside a tracing context. It is defined as an attribute with the ‘**@property**’ annotation and can be a List of ‘**QuantumVariable**’ objects too, if outside of a tracing context.
- ‘**shape: int | np.integer**’ – this attribute can be a normal integer or a numpy integer. It determines the shape of the ‘**QuantumArray**’ object. It is defined as an attribute with the ‘**@property**’ annotation and is a tuple of integers.
- ‘**qs: QuantumSession**’ – this is the ‘**QuantumSession**’ object in which the ‘**QuantumArray**’ object becomes embedded in. ‘**qs**’ gets instantiated within the constructor and is optional.

The attributes of the class are:

- ‘**ind_array: jnp.array**’ – a jax numpy array used as a central data structure to enable fast compilation to the ‘**QuantumArray**’.
- ‘**qtype_template: QuantumVariableTemplate**’ – a template used to construct the ‘**qtype**’ with a ‘**DynamicQubitArray**’
- ‘**qs: QuantumSession**’ – this ‘**QuantumSession**’ object is important for handling session data, such as tracing qubits.
- ‘**qb_array: DynamicQubitArray**’ – this ‘**DynamicQubitArray**’ is used to construct the ‘**qtype**’ and is used for tracing
- ‘**qv_list: List&lt;QuantumVariable&gt;**’ – this List of ‘**QuantumVariable**’ objects is used for indexing the ‘**QuantumVariables**’ the ‘**QuantumArray**’ holds.
- ‘**size: int**’ – This is the size of the ‘**QuantumArray**’ object.
- ‘**ndim: int**’ – This is how many dimensions the ‘**ind_array**’ object has.

#### Class methods:

The class has many dunder methods that alter the functionality how Qrisp uses arithmetics, representation and other operations on a ‘**QuantumArray**’ object. Furthermore, this class contains internal helper methods that support the implementation of arithmetic operations. In the following is a differentiation in dunder methods, standard methods and internal helper methods:

Dunder methods:

- ‘**\__getitem__**’ – this dunder method changes the logic of the indexing operation. It allows retrieving either a single ‘**QuantumVariable**’ or a sliced ‘**QuantumArray**’. The method also supports quantum indexing, where a ‘**QuantumFloat**’ can be used as an index, returning a ‘**QuantumEnvironment**’ containing the selected array element.
- ‘**\__setitem__**’ – this dunder method changes the logic of assignment to array elements. It encodes classical values into the selected slice or element of the ‘**QuantumArray**’.
- ‘**\__matmul__**’ – this dunder method changes the logic of the matrix multiplication operator (@). It performs quantum matrix multiplication between two ‘**QuantumArray**’ objects or between a ‘**QuantumArray**’ and a classical NumPy matrix.
- ‘**\__rmatmul__**’ – this dunder method implements right-side matrix multiplication so that multiplication works when a ‘**QuantumArray**’ appears on the right side of the @ operator.
- ‘**\__iter__**’ – this dunder method enables iteration over the elements of the ‘**QuantumArray**’, returning a ‘**QuantumArrayIterator**’ that iterates through the flattened array elements.
- ‘**\__array_ufunc__**’ – this dunder method integrates the ‘**QuantumArray**’ with NumPy’s universal function system. It intercepts operations such as np.matmul and redirects them to the corresponding ‘**QuantumArray**’ implementation.
- ‘**\__len__**’ – this dunder method defines the length of the ‘**QuantumArray**’. It returns the length of the first dimension of the internal index array.
- ‘**\__str__**’ – this dunder method defines the string representation of the ‘**QuantumArray**’. In normal mode it returns the measurement results of the array, while in tracing mode it returns a placeholder string describing the array shape.
- **‘\__add_\_’** – this dunder method changes the logic of the addition operation. It performs element-wise quantum addition between two ‘**QuantumArray**’ objects or between a ‘**QuantumArray**’ and a classical scalar or array.
- ‘**\__sub__**’ – this dunder method changes the logic of the subtraction operation. It performs element-wise quantum subtraction between two arrays or between a ‘**QuantumArray**’ and classical values.
- ‘**\__mul__**’ – this dunder method changes the logic of the multiplication operation. It performs element-wise quantum multiplication between arrays or between a ‘**QuantumArray**’ and classical values.
- ‘**\__eq__**’ – this dunder method changes the logic of the equality comparison. It performs element-wise comparison between arrays or classical values and returns a ‘**QuantumArray**’ of ‘**QuantumBool**’.
- ‘**\__ne__**’ – this dunder method changes the logic of the inequality comparison. It returns a ‘**QuantumArray**’ containing the result of element-wise inequality tests.
- **‘\__gt__**’ – this dunder method changes the logic of the greater-than comparison. It returns a ‘**QuantumArray**’ of ‘**QuantumBool**’ values.
- **‘\__ge__**’ – this dunder method changes the logic of the greater-than-or-equal comparison.
- **‘\__lt__**’ – this dunder method changes the logic of the less-than comparison.
- ‘**\__le__**’ – this dunder method changes the logic of the less-than-or-equal comparison.
- ‘**\__iadd__**’ – this dunder method changes the logic of the in-place addition operation. It performs element-wise quantum addition and updates the array directly.
- ‘**\__isub__**’ – this dunder method changes the logic of the in-place subtraction operation. It subtracts values from the existing ‘**QuantumArray**’.
- ‘**\__imul__**‘– this dunder method changes the logic of the in-place multiplication operation. It multiplies the current ‘**QuantumArray**’ by another array or classical value in place.
- ‘**\__lshift__**’ – this dunder method changes the logic of the left shift operator (<<). It allows injecting a quantum function into the array so the function operates on each element.
- ‘**\__lshift_o__**’ – this method is a variant of the injection operator that redirects quantum functions to operate on the entire ‘**QuantumArray**’.

Normal methods:

- ‘**encode**’ – this method initializes the ‘**QuantumArray**’ with classical values by encoding them into the quantum registers. It sets the array into the corresponding computational basis state.
- ‘**reshape**’ – this method changes the shape of the ‘**QuantumArray**’ without allocating new qubits. It returns a view with the specified shape, similar to NumPy’s reshape.
- ‘**flatten**’ – this method flattens the ‘**QuantumArray**’ into a one-dimensional array view without allocating new qubits.
- ‘**ravel**’ – this method ravels the array into a one-dimensional view, similar to NumPy’s ravel.
- ‘**transpose**’ – this method rearranges the axes of the ‘**QuantumArray**’, returning a view with the axes permuted. The method can receive multiple integers (thus n\*int)
- ‘**swapaxes**’ – this method swaps two axes of the ‘**QuantumArray**’, returning a new view of the array.
- ‘**concatenate’** – this method concatenates two ‘**QuantumArray**’ objects along a specified axis. The arrays must have compatible ‘**qtype**’ definitions.
- ‘**delete**’ – this method deletes all ‘**QuantumVariables**’ contained in the array by releasing their qubits. Optionally, it can verify that the qubits are in the |0⟩ state.
- ‘**duplicate**’ – this method creates a fresh ‘**QuantumArray**’ with the same ‘**qtype**’ and shape. If the ‘**init**’ parameter is set to True, the values from the original array are copied into the new one.
- ‘**measure**’ – this method measures each element of the ‘**QuantumArray**’ and returns a classical array containing the measurement results.
- ‘**get_measurement**’ – this method executes the ‘**QuantumCircuit**’ and retrieves the measurement distribution of the entire array. The results are returned as a dictionary mapping ‘**OutcomeArray**’ objects to probabilities.
- ‘**decoder**’ – this method converts a measurement result (represented as an integer basis state index) into a classical ‘**OutcomeArray**’ representing the measured values of the ‘**QuantumArray**’.
- ‘**most_likely**’ – this method performs a measurement and returns the most probable outcome state of the array.

Internal helper methods:

- ‘**\_element_wise_out_of_place_injection**’ – this internal method applies a function element-wise and returns a new ‘**QuantumArray**’ containing the results.
- ‘**\_element_wise_in_place_call**’ – this internal method applies a function element-wise directly on the existing ‘**QuantumArray**’.
- ‘**\_validate_arithmetic**’ – this internal method validates the compatibility of operands for element-wise arithmetic operations, checking both type and shape.

#### Details and design decisions:

The class features many different types of dunder and helper methods, they come as **&lt;<helper&gt;>**, **&lt;<operation&gt;>**, **&lt;<arithmetic&gt;>** and **&lt;<indexing&gt;>**. The ‘**@lifted**’ annotation is described in the diagram as **&lt;<lifted&gt;>**. The class has 2 aggregations: ‘**QuantumSession**’ and a List of ‘**QuantumVariable**’ objects, as they can exist outside a ‘**QuantumArray**’ object. Additionally the class has 4 Aggregations to ‘**jnp.array**’, ‘**QuantumVariableTemplate**’, ‘**DynamicQubitArray**’ and a (list of) ‘**QuantumVariable**’ object(s).

### QuantumArrayIterator

#### Class functionality:

This class supplies a ‘**QuantumArrayIterator**’ that can be used for traversing a ‘**QuantumArray**’. It is implemented like a classical Iterator class.

#### Class constructor and attributes:

The class constructor receives a ‘**QuantumArray**’ for traversal. The counter is instantiated in the class constructor as a integer.

#### Class methods:

The only method of this class is the ‘**\__next__**’ method, used to obtain the next element and to increase the counter

#### Details and design decisions:

The class has one method labelled with &lt;<iterator&gt;> to imply this method is used for iteration.