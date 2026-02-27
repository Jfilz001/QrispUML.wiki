Welcome to the QrispUML wiki!

# Introduction

This documentation is dedicated to the class diagrams provided at (*insert*) for Eclipse Qrisp. The documentation refers to the discovery of classes of Eclipse Qrisp and their respective UML class diagram, special features that were defined during the design process and additions if necessary.

Eclipse Qrisp, hereinafter referenced by "Qrisp", is a high-level quantum programming language that provides many functions and quantum algorithms to the user. It provides a low-threshold interface for getting started with quantum programming and enables code execution on quantum backends.

Qrisp implements 110 classes to this date (15.10.2025). Out of these 110 classes the source code was analyzed to determine datatypes and relationships. UML class diagrams are typically looking at classes from a statically typed viewpoint. Qrisp is implemented with the programming language Python as an embedded Domain Specific Language (eDSL) and is thus a dynamically typed programming language. This makes it challenging to find appropriate datatypes for function parameters, return values or properties of the class. Only with careful consideration and testing it was achievable to determine static datatypes. 

The classes are at times in relationship with each other but not specified further, this decision of design was taken to reduce redundancy across the diagrams. Refer to {*page*} for a detailed referral to specific classes.

The efforts accumulated to {*number*} of class diagrams. They summarize classes that were deemed as fitting, by either having a close relationship to each other or sharing similar concepts. In the following listing are the categories in which classes have been placed. <br>
- Backends
- Hamiltonian
- Permeability
- Operations
- QuantumManagement
- Tensors
- Primitives
- Other

The first chapter of this document is dedicated to provide a quick overview of the UML class diagrams listed above. The general purpose of the class diagrams is explained, and the described classes are defined. The second chapter goes into detail about the individual classes outlining design decisions, special annotations, and specific implementation details.

# Quick Overview:

## Backend

Qrisp supports the execution of Quantum Gates on various quantum backends, including IQM, AQT and IBM. The Backends UML class diagram joins all classes Qrisp implements to enable the interaction with Backends.<br>
**Classes described in Backends:**

- BackendClient
- VirtualBackend
- BackedServer
- QiskitBackend
- QiskitRuntimeBackend
- BatchedBackend
- AQTBackend

Read more about Backends {*here*}

## Hamiltonian

Qrisp provides a easy to use interface for simulating complex quantum behaviour of the total energy of systems, with the fundamental concept of Hamiltonians. They can be used to analyze complex interactions, for example simulating molecules in chemistry [1], but also have engineering [2], nanotechnology [3] and many more applications. The Hamiltonian UML class diagram shows all classes regarded to Hamiltonian simulation with its operations. 

**Classes described in Hamiltonian:**

- Hamiltonian
- FermionicOperator
- BoundQubitOperator
- QubitOperator

Read more about Hamiltonian {*here*}

## Permeability

Permeability is introduced into Qrisp’s implementation of uncomputation to generalize the concept of a controlled operation [4]. Qrisp uses the following classes to represent a DAG (directed acyclic graph) as a Permeability Graph, which is implemented as a subclass of NetworkX’s DiGraph class, whose details are omitted here.

**Classes descirbed in Permeability:**

- UnqompNode
- AllocNode
- DeallocNode
- TerminatorNode
- InstructionNode
- PermeabilityGraph

Read more about Remeability {*here*}

## Operations

In quantum computing there are various operations to manipulate the state of qubits within circuits. The classes listed below are implemented in Qrisp to provide basic functionalities such as quantum gates or measurements. Note that these classes represent operations that are appended to circuits, rather than circuits themselves. The class TruthTable is also included in the diagram for completeness and clarity.

**Classes described in Operations:**

- Operation
- U3Gate
- PauliGate
- PTControlledOperation
- ControlledOperation
- CustomControlOperation
- GZZ_wrapper
- GXX_wrapper
- QuasiRZZ
- CLControlledOperation
- ConjugatedOperation
- GidneyLogicalAND
- GraySynthGate
- JonesToffoli
- LogicSynthGate
- TruthTable

Read more about Operations {*here*}

## QuantumManagement

Qrisp provides a variety of classes to handle quantum variables. Session, circuit, and quantum state management are handled in different classes and provide a comprehensive framework of automation, maintaining interoperability with low-level representations like OpenQASM [5]. Following classes implement stated functionalities.

**Classes described in QuantumManagement:**

- BufferedQuantumState
- QuantumState
- ‘QuantumCircuit’
- ‘QuantumSession’
- Instruction
- GroupedInstruction

Read more about QuantumManagement {*here*}

## Tensor

Qrisp supports tensor algebra similar to NumPy, but adapted for quantum states. With the classes listed below, Qrisp implements miscellaneous types of arrays. The framework includes TensorFactor, a class that holds an instance of one of the array classes. The class also provides slicing, reshaping, tensor-contraction and matrix multiplication operations.

**Classes described in Tensor:**
- BiArray
- DenseBiArray
- DummyBiArray
- SparseBiArray
- TensorFactor

Read more about Tensor {*here*}

## QEnvironment and QPrimitive
Qrisp supplies multiple environments that can be accessed with the python statement with. Qrisp treats these as if working with unmanaged resources, such as file streams. The environments are evaluated and result in an object that supports the context management protocol. For this the dunder methods ‘__enter__’ and ‘__exit__’ must be individually specified for the classes. Additionally the ‘QuantumPrimitive’ class and descendants are specified as the ‘QuantumEnvironments’ inherit from it.

**Classes described in QEnvironemnt**
- QuantumPrimitive
- OperationPrimitive
- QuantumEnvironment
- ClControlEnvironment
- ConjugationEnvironment
- ControlEnvironment
- CustomControlEnvironment
- GateWrapEnvironment
- GMSEnvironment
- IterationEnvironment
- JIterationEnvironment
- JRangeIterator
- ConditionEnvironment
- InversionEnvironment

Read more about QEnvironment and QPrimitive {*here*}

# Diagram Explanation

In the following chapter the details of the depicted classes are explained. Furthermore, interesting functionalities, attributes, constructors, methods, details and design choices are disclosed. 

Dictionaries are written as Maps, since they serve the same purpose and are more generally seen in UML class diagrams.
Sometimes datatypes are listed with logical OR Operations (|) – this implies that due to the dynamic typing of the eDSL there are multiple datatypes possible.

The dunder methods or decorators have <<>> descriptions in the diagram to describe the ground concept of the methods functionality.

Every class attribute that has already been described in the parent class will not be referenced in the child class in the diagrams.

In Python, class attributes describe what is in other statically typed object oriented languages considered to be a static method. When the documentations refers to class attributes it is refered to how classical object oriented languages define class attributes. Python class attributes are referred to as static methods, with an underlining.
