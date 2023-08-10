Detector in SolGo

The detector package in SolGo serves as a utility structure that offers functionalities to detect and analyze Solidity source code. It's designed to encapsulate various components such as the context, sources, ABI builder, and solc compiler selector, providing a comprehensive toolset for Solidity analysis.

### What is a Detector?

A `Detector` is a structure in SolGo that provides a suite of methods to analyze Solidity source code. It's equipped with:

- **GetContext:** Context associated with the Detector.
- **GetSources:** Solidity source files associated with the Detector.
- **GetABI:** Provides access to the ABI builder instance.
- **GetIR:** Provides access to the intermediate representation (IR) builder instance.
- **GetAST:** Provides access to the abstract syntax tree (AST) builder instance.
- **GetParser:** Provides the parser associated with the Detector.
- **GetSolc:** Returns the solc compiler selector.
- **GetOpcodes:** Decompiles the bytecode of the contract, transaction, or log to EVM opcodes from a provided byte array.
- **GetOpcodesFromHex:** Similar to `GetOpcodes`, but accepts a hexadecimal string as input.

Each of these methods offers a unique functionality, allowing users to delve deep into the intricacies of Solidity source code. Whether you're looking to generate an AST, decompile opcodes, or select a specific version of the solc compiler, the `Detector` provides the necessary tools to achieve your goals.

> **Note:** By executing `NewDetectorFromSources()`, the provided Solidity code will **NOT** be automatically be parsed. This ensures that the source code is ready for parsing when needed instead of at time of creation of new detector.
