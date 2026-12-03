# Consultas SAT — descargas

Aquí **sólo** viven los instaladores de Consultas SAT (Mac y Windows) y sus sellos de verificación (`.sha256`).

- **Código de la app:** no está aquí (repo privado).
- **e.firmas, contraseñas, bases de clientes:** nunca van aquí.
- **Bajar la última versión:** [Releases → Latest](https://github.com/femjwdnked/ConsultasSAT-descargas/releases/latest)

## Archivos de cada versión

| Archivo | Para qué |
|---|---|
| `ConsultasSAT-Mac.zip` | App para Mac |
| `ConsultasSAT-Mac.zip.sha256` | Huella SHA-256 del zip |
| `ConsultasSAT.exe` | App para Windows |
| `ConsultasSAT.exe.sha256` | Huella SHA-256 del exe |

La app, al actualizarse sola, compara el archivo con su `.sha256` y **no instala** si no coinciden. Desde la web también puedes bajar el `.sha256` y comprobar a mano (`shasum -a 256` en Mac; `Get-FileHash` en Windows).

## Aviso del sistema la primera vez

La app no lleva el sello de paga de Apple ni de Microsoft. Es normal que Mac o Windows avisen la primera vez. Las instrucciones están en cada Release y en [cliks.mx/instalar](https://cliks.mx/instalar.html).

## Qué no subir a este repo

Nada de código fuente, `.env`, llaves, certificados (`.cer`, `.key`, `.p12`, `.pem`) ni bases de datos. Si hace falta cambiar el texto de este README, hazlo por pull request.
