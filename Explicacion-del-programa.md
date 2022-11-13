# Workspace de Anchor

Cuando se crea un proyecto en Anchor, se generan varias carpetas:

![image](https://user-images.githubusercontent.com/41241094/201536736-ef8cad45-8804-49a7-838b-043d9857dfb2.png)

* En la carpeta .anchor, se encuentran los logs de las sesiones en las que el programa estuvo en ejecución. También, se crea una carpeta test-ledger en la que está el validador local de solana para cuando se ejecutan las pruebas unitarias.

* En migrations están los scripts de despliegue y migración de los programas.

* En node_modules, las librerías necesarias para las pruebas, ya que en la carpeta tests hay un archivo typescript dónde se importan varias librerías y se definen las pruebas unitarias.

* En programs, se encuentran todos los programas, en este caso solo hay uno creado que se llama solana-artworks, y dentro de esta carpeta hay un archivo rust en el que se define el programa. Cargo.toml es el archivo de configuración de los paquetes y dependencias de Rust. Xargo.toml es otro archivo de configuración sobre el compilador de Rust.

* En target se encuentra el build del programa de Solana. Dentro de la carpeta types está el archivo typescript con la interfaz que utiliza el front para comunicarse con el programa de Solana.

* Por último, en la carpeta principal hay varios archivos de configuración, entre estos Anchor.toml para definir la configuración general del workspace, y Cargo.toml indica la dirección de los programas del workspace.

# Lógica del programa

Se encuentra en el archivo lib.rs:

![image](https://user-images.githubusercontent.com/41241094/201537507-64ca54ed-adc6-46e9-9678-5184df681622.png)

En está línea de código se importa la librería de Anchor:

![image](https://user-images.githubusercontent.com/41241094/201537632-9f43347d-4788-4044-bb3f-b0cdbde3d98b.png)

El declare_id es dónde se guarda la dirección el program id del programa de Solana:

![image](https://user-images.githubusercontent.com/41241094/201537649-fd507721-3709-477c-b836-5183c7d55067.png)

La lógica del programa está en #[program]. Super sirve para acceder a las funciones privadas del módulo padre. En la función de inicialización del programa se pasa como parámetro el contexto, el cual permite deserializar los datos de la cuenta Initialize y así acceder a sus atributos. Como los programas o Smart Contracts de Solana no guardan estado, se hace uso de las cuentas para que guarden la información. Por esto, se debe obtener la referencia mutable a los datos con &mut; lo que permite modificar los atributos de la cuenta que se acaba de referenciar, en este caso se asigna el dueño del programa, la url de la imagen y el título. 

![image](https://user-images.githubusercontent.com/41241094/201537752-3cad5a8c-fa08-4aea-a388-24086e2a653f.png)

Las estructuras de datos de las cuentas en Solana se definen en las siguientes líneas de código, en este caso una imagen de un artista tiene una URL y un título. Utilizando el atributo #[derive(Accounts)] se deserializan las cuentas de Solana para que sean únicas y se generan automáticamente nuevos elementos sobre los datos. Por otro lado, el usuario que va a pagar la transacción sobre el programa se obtiene de la PublicKey de la wallet. 

* Space define el espacio total de la cuenta, primero hay 8 bytes del identificador de la cuenta, 32 bytes de la public key del dueño y el tamaño de la url de la imagen y el título. 
* Los seeds sirven como identificador único de cada cuenta, por esto no es posible que un determinado usuario tenga dos obras de arte con el mismo nombre y la misma URL. 
* El bump representa los 8 bits adicionales en caso de que se requiera obtener una dirección válida por fuera de la [curva elíptica](https://docs.solana.com/developing/programming-model/calling-between-programs#hash-based-generated-program-addresses).

![image](https://user-images.githubusercontent.com/41241094/201537782-5053a444-c671-4f15-ada7-1227bad57d63.png)


