# Solana Hello World - Wiki

- [Explicación del programa](Explicacion-del-programa)
- [Ejecución del programa](Ejecucion-del-programa)

# Ejecución del programa

Este tutorial ha sido probado en Linux, distribución Ubuntu 22.04.1 LTS. Se hace uso de [WSL2](https://learn.microsoft.com/en-us/windows/wsl/install) en Windows 10 para virtualizar Linux. En caso de que se use otro sistema operativo es posible encontrar las instrucciones en la página de instalación.

## Instalar dependencias

Note que se hace uso de Rust como lenguaje de programación para Solana y Anchor como framework, el cual facilita el desarrollo de dApps y la exportación del [IDL](https://en.wikipedia.org/wiki/Interface_description_language), que luego el front utilizará para comunicarse con el programa en Solana.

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

4. Instalar Node, Mocha y Yarn: ​

Mocha se utiliza para las pruebas unitarias. Yarn como manejador de dependencias. 

```
sudo apt-get install curl
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
```

Reiniciar la terminal, debe salir "nvm" al ejecutar el siguiente comando:

```
command -v nvm
```

Instalar la última versión estable de Node.js

```
nvm install --lts
node --version && npm --version
```

Si en Windows ya se tenía instalado npm, es posible que al utilizar el comando npm para instalar dependencias estas se instalen en Windows y no en Linux, para verificar que todo esté correcto es recomendado reiniciar WSL ejecutando `wsl --shutdown`, volver a abrir Ubuntu y ejecutar `which npm`. Debe salir como resultado `/home/usuario/.nvm/versions/node/v18.12.1/bin/npm`.

Instalar Mocha y Yarn

```
npm install -global mocha
npm install -global yarn
```

5. Crear una billetera de Solana local​:

Será la wallet desde dónde se crearán los programas a través del CLI de solana, como se hace deployment en un cluster de pruebas (localnet) se puede generar una nueva billetera sin necesidad de asignar una "passphrase"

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
**3. En el archivo Anchor.toml se debe cambiar la ruta de la wallet local por la que generó solana:**

![image](https://user-images.githubusercontent.com/41241094/199248277-f2cc590c-d06b-4d1d-8d80-a53e7fa6503e.png)

**4. Ejecutar las pruebas unitarias:**

Primero hay que tener balance en la red de Solana para hacer deploy del programa sobre el que se harán las pruebas. El [cluster](https://docs.solana.com/clusters) de localnet permite probar las aplicaciones generando tokens de SOL que no son reales. 

```
solana config set --url http://localhost:8899
solana airdrop 1000
solana balance
```

Luego, ejecutar las pruebas con mínimo 2 SOL de balance:

```
cd solana-artworks/
yarn
anchor test
```

En nuevas versiones de Linux puede haber un error del paquete openssl, para corregirlo:

``
wget http://nz2.archive.ubuntu.com/ubuntu/pool/main/o/openssl/libssl1.1_1.1.1f-1ubuntu2.16_amd64.deb
sudo dpkg -i libssl1.1_1.1.1f-1ubuntu2.16_amd64.deb
```

Si aparece algún error de alguna dependencia, agregar mocha y volver a ejecutar las pruebas unitarias:

```
yarn add ts-mocha
anchor test
```

Este debe ser el resultado:

![image](https://user-images.githubusercontent.com/41241094/201535200-5528a44d-e70b-4718-bc44-6ead0433a743.png)


**5. Deploy del programa en localnet:**

En una nueva terminal, ejecutar el validador de solana local:

```
solana-test-validator
```

Volver a la terminal anterior y ejecutar:

```
anchor deploy
```
Se obtendrá el program id

![image](https://user-images.githubusercontent.com/41241094/200174811-3887067b-14cf-4183-ae72-21e5cd73fcc4.png)

Cambiar en `solana-artworks/programs/solana-artworks/src/lib.rs` el program id de la línea 3 por el generado. También se debe cambiar en `solana-artworks/Anchor.toml` en la línea 4.

Posteriormente, hacer build y deploy:

```
anchor build
anchor deploy
```

Debe retornar el mismo program id.

**6. Colocar el program id en el front:**

En `react/public/solana_artworks.ts`, línea 51 y 105, se debe colocar el program id en el atributo metadata.

![image](https://user-images.githubusercontent.com/41241094/201533161-7e2e0381-8e61-4ee8-96ce-6aea44b82669.png)

**7. Instalar la billetera Phantom**

En este [link](https://decentralizedcreator.com/create-a-phantom-wallet/) se encuentran los pasos para instalar Phantom. 

Luego de instalarlo, es importante cambiar el cluster sobre el que interactúa la wallet, siguiendo estos pasos:

![image](https://user-images.githubusercontent.com/41241094/201534206-771d48c8-265f-46a3-9530-eb49218ad3b5.png)

Por último, para hacer el deploy debe haber balance en la wallet, de la misma forma que se agregaron tokens a la wallet local se agregan los tokens a la wallet de Phantom.

![image](https://user-images.githubusercontent.com/41241094/201534382-a101603d-c29d-4798-b1d1-22a0b07ed944.png)

Ejecutar el comando:

```
solana airdrop 1000 <Dirección que se acaba de copiar>
```

**8. Ejecutar el front:**

```
yarn
yarn dev
```

Finalmente, en localhost:3000 debe estar funcionando la aplicación.

Primero se piden permisos para poder leer la wallet de Phantom:

![image](https://user-images.githubusercontent.com/41241094/201534536-9bfd392b-11d9-475a-928e-ce732be1a832.png)

Se puede agregar las obras de arte. Como el "seed" o la forma de identificar cada obra de arte en la blockchain es una dirección de 32 bytes, no se debe pasar links de imagen mayores a este tamaño; [acortar](https://bitly.com/) los links es una opción. 

![image](https://user-images.githubusercontent.com/41241094/201534551-579896ad-2bb5-47c0-9517-26647620cf26.png)

Las obras agregadas estarán en la pantalla de inicio. 

![image](https://user-images.githubusercontent.com/41241094/201535401-6e96cfbc-b8b6-4b5e-a5e7-a1baebf9e50f.png)
