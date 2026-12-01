
[Tomcat.md](https://github.com/user-attachments/files/35705434/Tomcat.md)
# Tomcat: Investigación y descripción

## Resumen

- **Apache Tomcat:** servidor de aplicaciones web que permite ejecutar servlets Java y páginas JSP.
- **Catalina:** contenedor de servlets que ejecuta y gestiona las aplicaciones web. Sus bibliotecas se encuentran en `/usr/share/tomcat10/lib`.
- **Coyote:** recibe las peticiones HTTP y devuelve las respuestas al navegador. Sus conectores se configuran en `/etc/tomcat10/server.xml`.
- **Jasper:** transforma y compila las páginas JSP en servlets Java. Sus bibliotecas se encuentran en `/usr/share/tomcat10/lib`.
- **Manager y Host Manager:** permiten administrar las aplicaciones web y los hosts virtuales, respectivamente. Se instalan mediante el paquete `tomcat10-admin` y se encuentran habitualmente en `/usr/share/tomcat10-admin`.
- **bin y conf:** contienen los scripts de ejecución (`/usr/share/tomcat10/bin`) y los archivos de configuración (`/etc/tomcat10`).
- **webapps, lib y logs:** almacenan las aplicaciones (`/var/lib/tomcat10/webapps`), las bibliotecas (`/usr/share/tomcat10/lib`) y los registros (`/var/log/tomcat10`).
- **Flujo interno:** Coyote recibe la petición, Catalina selecciona la aplicación y ejecuta el servlet correspondiente. Si se solicita una JSP, interviene Jasper. Finalmente, Coyote devuelve la respuesta. Las aplicaciones pueden desplegarse mediante archivos `.war` en `webapps`.

## Instalación en Ubuntu

```bash
sudo apt update
sudo apt install default-jdk -y
java -version
sudo apt install tomcat10 tomcat10-admin -y
sudo systemctl status tomcat10
```


