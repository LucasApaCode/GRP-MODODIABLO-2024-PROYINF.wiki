Dentro de los riesgos identificados, podemos encontrar:

1. Conexión a internet: El contar o no con una conexión a internet puede afectar en caso de que se requiera utilizar una página web para descargar el proyecto, lo que afectaría completamente el uso de este. 
* El impacto de este riesgo es **alto**.
* La probabilidad de ocurrencia es **bajo**. 
* Para esto, la medida de mitigación del proyecto fue que fuera un archivo comprimido y descargable sin tener que contar con una conexión a internet. Estado del riesgo: **mitigado**.

2. Librerías: Dependiendo del ordenador en donde se utilice el proyecto, puede que tenga o no las librerías requeridas para utilizarlo, lo que afectaría directamente al uso de este. 
* El impacto de este riesgo es **medio** si se considera que es una fácil instalación. 
* La probabilidad de ocurrencia es **medio**. 

3. Calidad de la visualización: Este al ser un proyecto que permite visualizar y editar imágenes en formato DICOM, es fundamental que se mantenga la calidad de la imagen posterior a editarla. 
* El impacto de este riesgo es **medio**, ya que en caso de que haya problemas con la calidad de la imagen, se puede restaurar a la original. 
* La probabilidad de ocurrencia es **bajo**.

4. Compatibilidad: El formato DICOM al no ser muy común se debe garantizar que será compatible con el proyecto y que el rendimiento es óptimo.
* El impacto de este riesgo es **medio**.
* La probabilidad de ocurrencia es **bajo**.

5. Seguridad y confiabilidad: este proyecto al trabajar con imágenes de pacientes debe respetar las normas de privacidad hacia estos, para esto se implementarán formas de acceso para los especialistas únicamente.
* El impacto este riesgo es **alto**.
* La probabilidad de ocurrencia **bajo**.

Ordenados en base a su exposición: 
* Conexión a internet: alto x bajo = medio.
* Librerías: medio x medio = medio.
* Seguridad y confiabilidad: alto x bajo = medio.
* Calidad de la visualización: medio x bajo = medio bajo.
* Compatibilidad: medio x bajo = medio bajo.