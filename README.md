# Consultas SAT — descargas

Aquí **sólo** viven los instaladores de Consultas SAT (Mac y Windows), sus sellos de verificación (`.sha256`) y el manifiesto firmado.

- **Código de la app:** no está aquí (repo privado).
- **e.firmas, contraseñas, bases de clientes:** nunca van aquí.
- **Releases: PRIVADOS.** No se bajan a mano desde esta página. La descarga pasa por el servidor de Cliks (cuenta con prueba o pago activos) y da un enlace corto de un solo uso. Guía: [cliks.mx/instalar](https://cliks.mx/instalar.html).

## Archivos de cada versión

| Archivo | Para qué |
|---|---|
| `ConsultasSAT-Mac.zip` | App para Mac |
| `ConsultasSAT-Mac.zip.sha256` | Huella SHA-256 del zip |
| `ConsultasSAT.exe` | App para Windows |
| `ConsultasSAT.exe.sha256` | Huella SHA-256 del exe |
| `ConsultasSAT-manifiesto.json` | Lista firmada de huellas |
| `ConsultasSAT-manifiesto.json.sig` | Firma Ed25519 del manifiesto |

La app, al actualizarse sola, pide al servidor de licencias un boleto, baja el archivo, compara con el manifiesto firmado y **no instala** si no coinciden.

## Aviso del sistema la primera vez

La app no lleva el sello de paga de Apple ni de Microsoft. Es normal que Mac o Windows avisen la primera vez. Las instrucciones están en [cliks.mx/instalar](https://cliks.mx/instalar.html).

## Qué no subir a este repo

Nada de código fuente, `.env`, llaves, certificados (`.cer`, `.key`, `.p12`, `.pem`) ni bases de datos. Si hace falta cambiar el texto de este README, hazlo por pull request.

## Para Rodrigo (hacer Releases privados)

1. GitHub → este repositorio → **Settings** → **General** → Danger Zone / visibilidad: el repo puede seguir siendo público *o* privado; lo importante es que los **Release assets** no se sirvan sin autenticación.
2. Si el repo es **público**, GitHub sigue dejando bajar assets de Releases a cualquiera. Para cerrar eso: cambia el repo a **Private**, o mueve los instaladores a un almacén privado y deja de publicar assets públicos.
3. El token `GITHUB_TOKEN_DESCARGAS` del servidor (Render) debe poder leer Contents de este repo.
4. El token `TOKEN_DESCARGAS` del robot que **publica** (en `SAT_APP`) sigue siendo de escritura y **nunca** va en la app.
