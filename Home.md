# Ejecución del prototipo - Ubuntu 22.04.1 (WSL 2)

## Instalar dependencias

1. Instalar Solana https://docs.solana.com/cli/install-solana-cli-tools​
2. Instalar Rust https://doc.rust-lang.org/book/ch01-01-installation.html​
3. Instalar Anchor: ​

`cargo install --git https://github.com/project-serum/anchor anchor-cli --locked​`

`cargo install --git https://github.com/project-serum/anchor --tag v0.25.0 anchor-cli --locked​`

`anchor --version​`
4. Instalar Node y Mocha: ​
`npm install -g mocha`
5. Crear una billetera de Solana local​
`solana-keygen new​`
`solana config get​`
`solana address​`

Se hace uso de Rust como lenguaje de programación para Solana y Anchor como framework para facilitar el desarrollo y la exportación del IDL (Interface Description Language) que luego el front utilizará para comunicarse con el programa en Solana.

## Ejecutar dApp

