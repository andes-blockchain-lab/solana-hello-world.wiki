# Ejecución del prototipo
Este tutorial ha sido probado en Linux, distribución Ubuntu 20.04.05 LTS. Se hace uso de [WSL2](https://learn.microsoft.com/en-us/windows/wsl/install) en Windows 10 para virtualizar Linux. En caso de que se use otro sistema operativo es posible encontrar las instrucciones en la página de instalación.

## Instalar dependencias

Note que se hace uso de Rust como lenguaje de programación para Solana y Anchor como framework, el cual facilita el desarrollo de dApps y la exportación del [IDL](https://en.wikipedia.org/wiki/Interface_description_language) que luego el front utilizará para comunicarse con el programa en Solana.

1. Instalar [Solana](https://docs.solana.com/cli/install-solana-cli-tools​)

Se utiliza la versión 1.8.16 de Solana.

```
sh -c "$(curl -sSfL https://release.solana.com/v1.8.16/install)"
```
2. Instalar [Rust](https://doc.rust-lang.org/book/ch01-01-installation.html​)

Se utiliza la versión 1.2 del protocolo TLS para Rust.
```
curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh
source $HOME/.cargo/env
rustup --version
cargo --version
```
3. Instalar [Anchor](https://book.anchor-lang.com/getting_started/installation.html): ​

Se utiliza la versión 0.21.0 de Anchor.

```
sudo apt-get update && sudo apt-get upgrade && sudo apt-get install -y pkg-config build-essential libudev-dev libssl-dev
cargo install --git https://github.com/project-serum/anchor --tag v0.21.0 anchor-cli --locked
anchor --version​
```

4. Instalar Node y Mocha: ​

Mocha se utiliza para las pruebas unitarias. 

```
sudo apt install nodejs npm
sudo npm install -g mocha
```
5. Crear una billetera de Solana local​:
```
solana-keygen new​
solana config get​
solana address​
```

## Ejecutar dApp

**1. Clonar el repositorio:**
```
git clone https://github.com/andes-blockchain-lab/solana-hello-world
```

**2. Abrir el repositorio en VSCode u otro editor de texto.**

En WSL2 se puede abrir VSCode en windows para poder editar los archivos de una forma más fácil:
```
cd solana-hello-world/
code .
```
**3. En el archivo Anchor.toml se debe cambiar la dirección de la wallet local por la que generó solana:**

![image](https://user-images.githubusercontent.com/41241094/199248277-f2cc590c-d06b-4d1d-8d80-a53e7fa6503e.png)

**4. Ejecutar las pruebas unitarias:**

Primero hay que tener balance en la red de Solana para hacer deploy del programa sobre el que se harán las pruebas. El [cluster](https://docs.solana.com/clusters) de devnet permite probar las aplicaciones generando tokens de SOL que no son reales. 

```
solana config set --url https://api.devnet.solana.com
solana airdrop 1
solana balance
```
Luego, ejecutar las pruebas con mínimo 2 SOL de balance:

```
cd solana-artworks/
anchor test
```

**5. Deploy del programa en la devnet:**

```
anchor deploy
```
Se obtendrá el program id

![image](https://user-images.githubusercontent.com/41241094/200174811-3887067b-14cf-4183-ae72-21e5cd73fcc4.png)

Luego, hacer deploy nuevamente con el id generado:

```
anchor build
anchor deploy
```

**6. Colocar el program id en el front:**

En react/public/solana_artworks.ts se debe colocar el program id en el atributo metadata.

**7. Ejecutar el front:**

```
yarn
yarn dev
```
Finalmente, en localhost:3000 debe estar funcionando la aplicación. Se debe tener la extensión de Phantom instalada y cambiar el cluster de solana a devnet o localnet según sea el caso. 