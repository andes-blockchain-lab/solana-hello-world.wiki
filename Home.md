# Ejecución del prototipo
Este tutorial está diseñado para Linux haciendo uso de [WSL2](https://learn.microsoft.com/en-us/windows/wsl/install). En caso de que se use otro sistema operativo es posible encontrar las instrucciones en la página de instalación.

## Instalar dependencias

Note que se hace uso de Rust como lenguaje de programación para Solana y Anchor como framework, el cual facilita el desarrollo de dApps y la exportación del [IDL](https://en.wikipedia.org/wiki/Interface_description_language) que luego el front utilizará para comunicarse con el programa en Solana.

1. Instalar [Solana](https://docs.solana.com/cli/install-solana-cli-tools​)
```
sh -c "$(curl -sSfL https://release.solana.com/v1.14.6/install)"
```
2. Instalar [Rust](https://doc.rust-lang.org/book/ch01-01-installation.html​)
```
curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh
source $HOME/.cargo/env
rustup --version
cargo --version
```
3. Instalar [Anchor](https://book.anchor-lang.com/getting_started/installation.html): ​

```
cargo install --git https://github.com/project-serum/anchor anchor-cli --locked
cargo install --git https://github.com/project-serum/anchor --tag v0.25.0 anchor-cli --locked​
anchor --version​
```
4. Instalar Node y Mocha: ​
```
npm install -g mocha
```
5. Crear una billetera de Solana local​
```
solana-keygen new​
solana config get​
solana address​
```


## Ejecutar dApp

