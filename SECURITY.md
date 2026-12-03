# Seguridad — ConsultasSAT-descargas

## Qué hay aquí

Este repositorio público guarda **instaladores** de Consultas SAT y sus archivos `.sha256`. No guarda el código fuente, e.firmas, contraseñas ni datos de clientes.

## Cómo reportar un problema

Si crees que un instalador fue alterado, que hay un secreto expuesto o que alguien publicó una versión que no es de Cliks:

1. Escribe a **contacto@cliks.mx** (o Instagram [@cliks.mx](https://ig.me/m/cliks.mx) / WhatsApp del sitio).
2. Indica la etiqueta del Release (por ejemplo `v1.41`) y el nombre del archivo.
3. No pegues e.firmas, contraseñas ni bases de datos en el correo.

## Modelo de confianza (claro y limitado)

- Cada Release trae el archivo y su huella SHA-256.
- La app compara las dos antes de actualizarse sola.
- Eso protege contra una descarga cortada o cambiada **en el camino**.
- Si alguien con permiso de escritura en **este** repo (o el token de publicación) cambia el archivo **y** el `.sha256`, la app no puede distinguir el original de uno falso. La defensa ahí es la cuenta de GitHub, los secretos de publicación y (a futuro) una firma de código de Apple/Microsoft.

## Comprobar un archivo a mano

1. Baja el instalador y su `.sha256` del mismo Release.
2. En Mac: `shasum -a 256 ConsultasSAT-Mac.zip` y compara con el contenido del `.sha256`.
3. En Windows (PowerShell): `Get-FileHash ConsultasSAT.exe -Algorithm SHA256` y compara.

Si no coinciden, **no abras** el archivo y avísanos.
