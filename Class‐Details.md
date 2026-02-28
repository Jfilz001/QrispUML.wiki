# Explanation

In the following chapter the details of the depicted classes are explained. Furthermore, interesting functionalities, attributes, constructors, methods, details and design choices are disclosed. 

Dictionaries are written as Maps, since they serve the same purpose and are more generally seen in UML class diagrams.
Sometimes datatypes are listed with logical OR Operations (|) – this implies that due to the dynamic typing of the eDSL there are multiple datatypes possible.

The dunder methods or decorators have <<>> descriptions in the diagram to describe the ground concept of the methods functionality.

Every class attribute that has already been described in the parent class will not be referenced in the child class in the diagrams.

In Python, class attributes describe what is in other statically typed object oriented languages considered to be a static method. When the documentations refers to class attributes it is refered to how classical object oriented languages define class attributes. Python class attributes are referred to as static methods, with an underlining.

# Backends

## Information about classes and methods
‘BackendClient’ and every subclass of it implements a ‘run’ method (except for AQTBackend), taking a ‘‘QuantumCircuit’’ as ‘qc’ and a number of ‘shots’. The ‘run’ method executes the ‘qc’, delivering measurement results in form of a dictionary, mapping a bitstring to an integer. Some classes have slight variations on parameters.

## BackendClient
### Class functionality:
‘BackendClients’ allows connecting to Qunicorn backend servers [6].
### Class attributes and constructor:
An object of the class can be instantiated by an IP-Adress as a String ‘api_endpoint’ and optionally providing a ‘port’ integer and ‘token’ string.
### Details and design decisions:
‘BackendClient’ is a central class in the Backends diagram, as many classes inherit from it.


