# Evaluación del código desarrollado
Las pruebas que se desarrollaron para el presente proyecto obtuvieron resultados negativos, sin embargo, esto no se veía reflejado en el uso real de la página, es decir, si se hacen la prueba directamente con la página web, los resultados eran positivos. Analizando lo obtenido, se concluyó que es un problema del back-end, probablemente sobre el formato de codificación de caracteres entre la interfaz web y el código del back-end. A pesar de que estos problemas no parecen graves para el usuario que utiliza la página web, pues al fin y al cabo puede realizar las tareas sin errores visibles, se considera importante reaccionar ante los fallos de las pruebas por si estos causan errores mayores, por ejemplo, en la seguridad, que quizá no son visibles a la hora de interactuar con la web, pero pueden darle espacio a comportamientos no deseados que no son visibles a simple vista.

Por esto, se puede decir que en términos de interacción del usuario, hay un avance más que significativo y positivo, sin embargo, por el lado del desarrollador o administrador, hay un importante espacio para realizar ajustes.

En cuanto a la arquitectura, la separación realizada entre el front-end y back-end en el código podrá ayudar a mitigar estos problemas posiblemente sin afectar la otra parte significativamente, aunque esta división añade el desafío de sincronización, como puede ser el caso de la codificación de caracteres, que deben ser coherentes entre ambas capas de la aplicación.

Además, probablemente se deberá segmentar aún más dentro de cada “end” para poder distinguir de mejor manera los distintos roles de los usuarios (como se hizo para el admin dashboard, quien es el único que tiene acceso a la creación de profesionales médicos) para poder por fin implementar la visualización de imágenes por usuario.
# Modificaciones de artefactos y código
Como se mencionó, se intentarán los siguientes cambios:
1. Sincronizar formato de codificación de caracteres.
2. Segmentar distintos roles de los usuarios en el código. - Esto implicará también identificar espacios comunes (por ejemplo, el login)

Estos dos cambios son necesarios para asegurar que las historias de usuario ya implementadas estén en el estado más estable posible antes de poner en marcha nuevas HU o funcionalidades que se podrían ver afectadas en sus comportamientos esperados. Con ello, podremos mitigar lo más posible la propagación de errores en las funcionalidades futuras. 

El segundo cambio no es de código, sino más bien de organización de este, por lo cual no se verá reflejado en el repositorio más allá de este documento.
![image](https://github.com/user-attachments/assets/27daf7d5-4ce0-455a-9612-18ae0c810a9f)

Si el cambio realizado de formato de codificación de texto no funciona, consideraremos en primer lugar que el error es de las unittest y no del programa e intentaremos hacer las pruebas nuevamente con un código distinto.

Si esto no funciona, se deberá seguir analizando el código con los mismos fines comentados.
Por otra parte, se tendrá en consideración el cambio de codificación en una carpeta segregada para poder controlar el comportamiento de la app sin generar nuevos errores (es decir, se mantiene un back-up del código original para detectar posibles errores nuevos creados por la modificación)

***

> La nueva versión fue incorporada en la carpeta "[fixes](https://github.com/LucasApaCode/GRP-MODODIABLO-2024-PROYINF/tree/main/fixes)".
> No se asocia a un HU pues es un cambio general de código.