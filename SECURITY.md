# Seguridad — ConsultasSAT-descargas

## Qué hay aquí

Este repositorio guarda **instaladores** de Consultas SAT, sellos `.sha256` y el manifiesto firmado. No guarda el código fuente, e.firmas, contraseñas ni datos de clientes.

Los **Releases deben ser privados** (repo privado, o assets que no se sirvan sin autenticación). La descarga pública pasa por el servidor de Cliks: cuenta con prueba o pago → boleto de un solo uso → CDN corto.

## Cómo reportar un problema

Si crees que un instalador fue alterado, que hay un secreto expuesto o que alguien publicó una versión que no es de Cliks:

1. Escribe a **contacto@cliks.mx** (o Instagram [@cliks.mx](https://ig.me/m/cliks.mx) / WhatsApp del sitio).
2. Indica la etiqueta del Release (por ejemplo `v1.43`) y el nombre del archivo.
3. No pegues e.firmas, contraseñas ni bases de datos en el correo.

## Modelo de confianza (claro y limitado)

- Cada Release trae el archivo, su huella SHA-256 y un manifiesto firmado (Ed25519).
- La app pide un boleto al servidor, baja el archivo, comprueba la firma del manifiesto y la huella.
- Eso protege contra una descarga cortada o cambiada **en el camino**, y evita que cualquiera baje sin cuenta.
- Si alguien con permiso de escritura en **este** repo (o el token de publicación) cambia el archivo **y** el manifiesto firmado con la llave privada de publicación, la app no puede distinguir el original de uno falso. La defensa ahí es la cuenta de GitHub, los secretos de publicación y (a futuro) una firma de código de Apple/Microsoft.

## Comprobar un archivo a mano

1. Baja el instalador (vía cliks.mx con tu cuenta) y su `.sha256` del mismo Release (si tienes acceso).
2. En Mac: `shasum -a 256 ConsultasSAT-Mac.zip` y compara con el contenido del `.sha256`.
3. En Windows (PowerShell): `Get-FileHash ConsultasSAT.exe -Algorithm SHA256` y compara.

Si no coinciden, **no abras** el archivo y avísanos.
