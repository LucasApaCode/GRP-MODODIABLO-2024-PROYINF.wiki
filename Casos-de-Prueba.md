## Casos de Prueba:
## Endpoint POST para LOGIN (HU1):

| Caso de Prueba                      | Salida Esperada              |
|-------------------------------------|------------------------------|
| Login cuenta inexistente            | "Usuario no existe"          |
| Login cuenta existente con password incorrecto | "Contraseña incorrecta"      |

## Endpoint GET para obtención de cabeceras DICOM (HU2):

| Caso de Prueba                      | Salida Esperada              |
|-------------------------------------|------------------------------|
| Subir archivo DICOM válido          | Cabeceras del archivo DICOM  |
| Subir archivo distinto a archivo DICOM | "Archivo no es DICOM"        |

