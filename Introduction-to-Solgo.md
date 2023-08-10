# Welcome!

**SolGo** stands as a beacon for developers navigating the intricate world of Solidity smart contracts. Crafted meticulously in Golang, SolGo is not just another parser; it's a comprehensive tool designed to transform Solidity source code into a structured format, paving the way for in-depth analysis.

Harnessing the power of Antlr and AntlrGo for grammar parsing, SolGo delves deep into the syntactic layers of Solidity code, metamorphosing it into a parse tree. This tree, rich in detail, can be traversed, analyzed, and manipulated, offering developers a unique perspective into their smart contracts.

But why Golang? The answer is simple: efficiency and power. As the blockchain ecosystem evolves, developers are seeking robust tools that can keep pace. SolGo, with its Golang foundation, promises speed, reliability, and a performance edge, making it an ideal choice for those keen on analyzing Solidity smart contracts with precision.

Whether you're a seasoned developer or a curious enthusiast, SolGo offers a suite of features that cater to a wide range of needs.

## Features:

- [x] **Protocol Buffers:** Provides a structured format for data, enabling effective analysis and a common interface for other tools. Supported languages include Go, Javascript, and plans for Rust and Python in the future.
- [x] **Abstract Syntax Tree (AST) Generation:** Constructs an AST for Solidity code, offering a detailed representation of the code's structure.
- [x] **Intermediate Representation (IR) Generation:** Generates a language-agnostic representation of the contract, capturing key elements like functions, state variables, events, and more.
- [x] **Application Binary Interface (ABI) Generation:** Parses contract definitions to generate ABI for individual contracts or groups of contracts.
- [x] **Opcode Decompilation and Execution Trees:** Decompiles bytecode into opcodes and provides tools for constructing and visualizing opcode execution trees.
- [x] **Syntax Error Handling:** Collects syntax errors encountered during parsing, offering detailed error information.
- [x] **Automatic Source Detection:** Integrates Solidity contracts from well-known libraries like OpenZeppelin.
- [x] **Ethereum Improvement Proposals (EIP) Registry:** Provides a structured representation of EIPs and Ethereum Request for Comments (ERCs).

Join us on this journey as we delve deeper into the world of Solidity, with SolGo as your trusted companion.