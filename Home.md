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

![paso1](/images/paso1.png)


2. Creamos archivos de lista que contienen la configuración para poder instalar MongoDB en nuestro sistema, para esto usamos el siguiente comando **echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list** Esto es para la versión 22.04 (Jammy)

![paso2](/images/paso2.png)

3. Actualizamos los paquetes locales de nuestro sistema, usando **sudo apt-get update**

![paso3](/images/paso3.png)

4. Instalamos los paquetes de MongoDB, usamos el comando **sudo apt-get install -y mongodb-org**


![paso4](/images/paso4.png)







