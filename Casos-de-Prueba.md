# Casos de Prueba:
## Endpoint POST para LOGIN (HU1):

| Caso de Prueba                      |Input | Salida Esperada              | Contexto de Ejecución               |
|-------------------------------------|------|------------------------------|-------------------------------------|
| Login cuenta inexistente            | Usuario inexistente. Cualquier contraseña | "Usuario no existe"          | Envío de solicitud POST a `/login`  |
| Login cuenta existente con password incorrecto |Usuario correcto. Contraseña incorrecta| "Contraseña incorrecta"      | Envío de solicitud POST a `/login`  |

## Endpoint GET para obtención de cabeceras DICOM (HU2):

| Caso de Prueba                      |Input| Salida Esperada              | Contexto de Ejecución                      |
|-------------------------------------|------|------------------------------|--------------------------------------------|
| Subir archivo DICOM válido          |Archivo .dcm| Cabeceras del archivo DICOM  | Envío de solicitud GET a `/dicom/headers`  |
| Subir archivo distinto a archivo DICOM |Archivo distinto a .dcm| "Archivo no es DICOM"        | Envío de solicitud GET a `/dicom/headers`  |

