# Instalación y Configuración de MySQL

## Información del Estudiante

- **Nombre completo:** Pedro Antonio Díaz V.
- **Sistema Operativo:** Windows

---

## Proceso de Instalación

A continuación se detalla de manera secuencial y profesional el proceso de instalación y configuración de MySQL Server y MySQL Workbench en el sistema operativo Windows:

1. **Descarga del instalador:**  
   Se ingresó al sitio web oficial de MySQL para descargar **MySQL Installer** (versión de comunidad 8.0.46). Se inició la descarga del paquete `.msi` correspondiente para Windows, monitoreando el progreso hasta su finalización.

2. **Configuración e instalación de MySQL Server:**  
   Una vez descargado el instalador, se ejecutó en el sistema. Se seleccionó el tipo de configuración **Server only** (Solo servidor) para proceder con la instalación limpia de la base de datos MySQL Server 8.0.46. El asistente llevó a cabo la instalación del servidor.

3. **Configuración del usuario root y contraseña:**  
   En la fase de configuración del servidor, se establecieron las características de red (utilizando el puerto predeterminado `3306` bajo protocolo `TCP/IP`). Posteriormente, se procedió a definir el método de autenticación y a configurar la credencial de acceso para el usuario administrador por defecto (`root`), estableciendo una contraseña segura. Finalmente, se aplicó la configuración para inicializar la base de datos y activar los servicios.

4. **Finalización de la instalación:**  
   Una vez aplicados de forma exitosa todos los pasos del asistente (creación de archivos de configuración, reglas de firewall, inicialización del servicio de Windows, etc.), se finalizó la instalación del servidor MySQL, confirmando su correcto funcionamiento en el sistema.

5. **Instalación y apertura de MySQL Workbench:**  
   A través del mismo MySQL Installer, se añadió el componente de **MySQL Workbench** (versión 8.0.47) para su descarga e instalación. Al completar el proceso, se inició la aplicación mostrando la pantalla de bienvenida con la instancia de conexión local preconfigurada.

6. **Creación y conexión con la instancia local:**  
   Se abrió la conexión por defecto denominada **Local instance MySQL80** ingresando la contraseña del usuario `root` establecida anteriormente. Se ejecutó una consulta de validación (`SELECT VERSION()...`) para verificar la comunicación exitosa y el correcto estado de funcionamiento del entorno de desarrollo.

---

## Galería de Evidencias

En esta sección se presentan de forma organizada las capturas de pantalla tomadas durante el proceso, vinculándolas directamente a los requisitos solicitados:

### Captura 1 — Instalación o descarga
*Evidencia del instalador ejecutándose y el proceso de descarga:*

![Descarga del Instalador](img/image1.png)
*Figura 1: Descarga del instalador de MySQL desde el portal oficial.*

![Progreso de Descarga](img/image2.png)
*Figura 2: Progreso de la descarga del instalador `.msi` en el navegador.*

![Inicio de Ejecución](img/image3.png)
*Figura 3: Ejecución del MySQL Installer en Windows.*

![Selección de Tipo de Instalación](img/image4.png)
*Figura 4: Selección del tipo de instalación (Server only).*

![Instalación Completada](img/image5.png)
*Figura 5: Finalización de la copia e instalación de archivos de MySQL Server.*

---

### Captura 2 — Configuración de credenciales
*Evidencia de la configuración y aplicación de la contraseña y credenciales del usuario root:*

![Configuración de Red y Puertos](img/image7.png)
*Figura 6: Configuración del tipo de servidor y asignación del puerto TCP/IP 3306.*

![Aplicación de la Configuración y Seguridad](img/image8.png)
*Figura 7: Aplicación y ejecución de las configuraciones de seguridad, inicialización de base de datos y credenciales del usuario root.*

![Instalación de Servidor Finalizada](img/image9.png)
*Figura 8: Confirmación del fin de la configuración exitosa del servidor.*

![Servidor Listo en MySQL Installer](img/image10.png)
*Figura 9: Panel de MySQL Installer confirmando que MySQL Server está correctamente instalado y listo.*

---

### Captura 3 — MySQL Workbench
*Evidencia de la instalación, apertura y acceso a la interfaz de administración de MySQL Workbench:*

![Selección de MySQL Workbench](img/image11.png)
*Figura 10: Selección e instalación de MySQL Workbench a través de MySQL Installer.*

![MySQL Workbench Abierto](img/image12.png)
*Figura 11: Interfaz de bienvenida de MySQL Workbench mostrando la conexión predeterminada **Local instance MySQL80**.*

---

### Captura 4 — Validación del entorno
*Evidencia de la validación del entorno mediante la ejecución de la consulta SQL y sus resultados en consola:*

La consulta utilizada para la validación fue:
```sql
SELECT VERSION() AS 'Versión de MySQL', 
       CURRENT_USER() AS 'Usuario Actual', 
       NOW() AS 'Fecha y Hora del Servidor';
```

![Validación de Consulta en Workbench](img/image13.png)
*Figura 12: Resultado de la consulta SQL ejecutada en MySQL Workbench, mostrando la versión `8.0.46`, el usuario activo `root@localhost` y la fecha del servidor.*
