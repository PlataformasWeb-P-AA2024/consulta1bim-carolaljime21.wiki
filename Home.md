CONSULTA 1 - CAROLINA ALVARADO

Tema: Instalación y creación de bases de datos en MongoDB 

<img src="https://www.conectasoftware.com/wp-content/uploads/2020/03/mongodb.jpg" alt="MongoDB" width="200px">{

### ¿Qué es MongoDB?

- MongoDB es una base de datos de documentos que ofrece una gran escalabilidad y flexibilidad, y un modelo de consultas e indexación avanzado.

- MongoDB almacena datos en documentos flexibles similares a JSON, por lo que los campos pueden variar entre documentos y la estructura de datos puede cambiarse con el tiempo

### ¿Cómo instalamos MongoDB en UBUNTU?

1. Importamos la llave pública que usa el paquete de MongoDB, en la terminal ingresamos el siguiente comando **sudo apt-get install gnupg curl** y para importar la llace pública usamos **curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | \
   sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg \
   --dearmor**

<image src="https://github.com/PlataformasWeb-P-AA2024/consulta1bim-carolaljime21/blob/main/images/paso1.png?raw=true" alt="paso1">

2. Creamos archivos de lista que contienen la configuración para poder instalar MongoDB en nuestro sistema, para esto usamos el siguiente comando **echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list** Esto es para la versión 22.04 (Jammy)

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-carolaljime21/blob/main/images/paso2.png?raw=true)

3. Actualizamos los paquetes locales de nuestro sistema, usando **sudo apt-get update**

<image src="https://github.com/PlataformasWeb-P-AA2024/consulta1bim-carolaljime21/blob/main/images/paso3.png?raw=true" alt="paso1">

4. Instalamos los paquetes de MongoDB, usamos el comando **sudo apt-get install -y mongodb-org**

<image src="https://github.com/PlataformasWeb-P-AA2024/consulta1bim-carolaljime21/blob/main/images/paso4.png?raw=true" alt="paso1">

# INICIALIZAMOS MONGODB

Para levantar el servicio de MongoDB en nuestro equipo,usamos el comando **sudo systemctl start mongod** Si no nos muestra errores, estarpia correcto, caso contrario nos mostraría un error como este: **Failed to start mongod.service: Unit mongod.service not found.** 

<image src="https://github.com/PlataformasWeb-P-AA2024/consulta1bim-carolaljime21/blob/main/images/mongo.png?raw=true" alt="paso1">

# INSTALAMOS MONGO COMPASS

¿Qué es mongo compass?

Consideramos a mongo compass como el visor de base de datos de MongoDB.

1. Descargamos MongoCompass con el siguiente comando **wget https://downloads.mongodb.com/compass/mongodb-compass_1.43.0_amd64.deb**

<image src="https://github.com/PlataformasWeb-P-AA2024/consulta1bim-carolaljime21/blob/main/images/paso1-compass.png?raw=true" alt="paso1">

2. Instalamos MongoCompass con el siguiente comando **sudo dpkg -i mongodb-compass_1.43.0_amd64.deb**

<image src="https://github.com/PlataformasWeb-P-AA2024/consulta1bim-carolaljime21/blob/main/images/paso2-compass.png?raw=true" alt="paso1">

3. Iniciamos MongoCompass **mongodb-compass**

<image src="https://github.com/PlataformasWeb-P-AA2024/consulta1bim-carolaljime21/blob/main/images/compass.png?raw=true" alt="paso1">

## Toda la información fue sacada de:
- https://www.mongodb.com/docs/compass/current/install/

- https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/

# BASE DE DATOS EN MONGODB

1. Creamos una base de datos en MongoDB haciendo uso de MongoCompass, la base de datos sería **data** y la colección **torneos**

<image src="https://github.com/PlataformasWeb-P-AA2024/consulta1bim-carolaljime21/blob/main/images/create-base.png?raw=true" alt="paso1">

