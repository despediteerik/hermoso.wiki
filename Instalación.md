Hay dos formas de instalar la aplicación, ya que de ambas formas requiere dependencias externas.

Si estás usando una distribución de linux o tenés Windows 10 con las últimas actualizaciones, no ténés que hacer nada – ¡ya funciona por defecto! Los caractéres de escape ANSI ya son compatibles con tu versión de la terminal.

La primera (y más fácil) forma de instalarlo si no tenés una pestaña de comandos compatible con ANSI es descargar e instalar _conemu_, un emulador de la pestaña de comandos que agrega soporte para colores, pestañas (para tener varias aplicaciones abiertas), etcétera. podés descargarla en [conemu.github.com](https://conemu.github.com).

La forma más definitiva, si todavía querés usar CMD tradicional, involucra descargar ANSICON. ANSICON es un programa que da soporte para poder agregar a la terminal carácteres de secuencia ANSI, lo cual va a permitir el uso de colores y formato dentro de la terminal.

Descargá la última versión en [adoxa.altervista.com/ansicon](http://adoxa.altervista.com/ansicon). dejalo en una carpeta del sistema donde no se elimine y [instalálo en tu PATH](https://medium.com/@01luisrene/como-agregar-variables-de-entorno-s-o-windows-10-e7f38851f11f], agregando una nueva variable de entorno con el nombre ANSICON y el directorio donde está tu carpeta de ANSICON. Cuando termines, abrí CMD y dirigite a la carpeta de ANSICON/x64 si tenés una PC de 64 bits, o x86 si es de 32 bits. Finalmente, ejecutá el comando `ansicon.exe –h`. ¡listo! ANSICON ya está instalado en la computadora.

Para terminar la instalación, dejá los archivos de la carpeta "hermoso" en el Lib de tu directorio de Python, comumnente encontrado en C:/Python/Lib. ¡Ya podés usar hermoso.py!
