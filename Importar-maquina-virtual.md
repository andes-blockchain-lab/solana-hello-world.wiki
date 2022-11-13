
**1. Dirigirse al [link](https://uniandes-my.sharepoint.com/:u:/g/personal/fs_rojas_uniandes_edu_co/EX-8TYaU0NtKlqhinVT6LMYBLh7pQRVvnsRYIvbNqPq9FA?e=lwdfAI) de descarga.**

**2. Abrir una consola en la dirección dónde está el archivo descargado:**

`Click derecho > Abrir en terminal`

**3. Listar las distribuciones instaladas:**

```
wsl --list
```

**4. Importar la distribución:**

El nombre de la distribución debe ser distinto al de las otras distribuciones instaladas, en caso de que haya.

```
wsl --import NombreDistribución C:\Users\NombreUsuarioWindows\Distros Ubuntu-Solana.tar
```

**5. Ejecutar la distribución:**

```
wsl --distribution NombreDistribución
```

Esta consola se ejecutara en modo root y en el directorio de descarga que estará en los archivos de Windows, por lo que se debe cambiar a un usuario no root y a un directorio de linux:

```
cd $HOME
nano /etc/wsl.conf
```

Escribir en el archivo

```
[user]
default=usuario
```

Guardar con `Control + X` y luego presionar `Y`

Reiniciar la distribución

```
wsl --terminate NombreDistribución
```

Para mayor comodidad y no tener que escribir siempre el comando `wsl --distribution`, abrir la distribución desde una terminal de Windows con `Windows + R` y escribir `wt`

![image](https://user-images.githubusercontent.com/41241094/201545396-a60bf648-f0e1-4161-87ea-9c2cfc0675c7.png)

Ahora en la terminal debe aparecer el usuario especificado, y estarán instalados todos los paquetes necesarios para correr el Hello World de Solana.