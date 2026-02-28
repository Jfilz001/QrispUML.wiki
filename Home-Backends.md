# Information about classes and methods
‘BackendClient’ and every subclass of it implements a ‘run’ method (except for AQTBackend), taking a ‘‘QuantumCircuit’’ as ‘qc’ and a number of ‘shots’. The ‘run’ method executes the ‘qc’, delivering measurement results in form of a dictionary, mapping a bitstring to an integer. Some classes have slight variations on parameters.
