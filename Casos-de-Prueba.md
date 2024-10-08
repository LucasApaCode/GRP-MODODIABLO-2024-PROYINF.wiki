# Casos de Prueba:
## Endpoint POST para LOGIN (HU1):

| Caso de Prueba                      | Salida Esperada              | Contexto de Ejecución               |
|-------------------------------------|------------------------------|-------------------------------------|
| Login cuenta inexistente            | "Usuario no existe"          | Envío de solicitud POST a `/login`  |
| Login cuenta existente con password incorrecto | "Contraseña incorrecta"      | Envío de solicitud POST a `/login`  |

## Endpoint GET para obtención de cabeceras DICOM (HU2):

| Caso de Prueba                      | Salida Esperada              |
|-------------------------------------|------------------------------|
| Subir archivo DICOM válido          | Cabeceras del archivo DICOM  |
| Subir archivo distinto a archivo DICOM | "Archivo no es DICOM"        |

