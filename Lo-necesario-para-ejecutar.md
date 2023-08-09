Dos cosas necesarias para tener una aplicación de Spring Boot y que se pueda ejecutar.

- La clase que actúa como **Main** debe tener (justo encima de la definición de la clase) el decorador/anotación `@SpringBootApplication` para indicar que se trata de una aplicación de Spring.
	- El decorador viene del paquete "org.springframework.boot.autoconfigure.SpringBootApplication".
   
- El siguiente paso es poner `SpringApplication.run(Main.class, args);` dentro del método "main" de la clase.
	- Esto viene del paquete "org.springframework.boot.SpringApplication".
   
- Al ejecutar la aplicación, ya tenemos un servidor (tomcat, en el puerto 8080) listo para recibir/escuchar peticiones.