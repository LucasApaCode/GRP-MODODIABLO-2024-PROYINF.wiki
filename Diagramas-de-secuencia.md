Respecto de las historias de usuario de la entrega 2, se generan los siguientes diagramas de secuencia:

1. HU: Como tecnólogo médico, quiero aplicar el filtro negativo a las imágenes cardiacas para
detectar irregularidades de manera clara y precisa.
![HU1](https://github.com/LucasApaCode/GRP-MODODIABLO-2024-PROYINF/assets/117328913/e130c5ba-3c01-4fec-b741-4bea26d73bab)

2. HU: Como médico radiólogo, quiero utilizar distintos mapas de colores en las imágenes
cardiacas para evaluar la función cardiaca de manera mas precisa. 
![HU2](https://github.com/LucasApaCode/GRP-MODODIABLO-2024-PROYINF/assets/117328913/aacdd5dc-e56b-4435-8622-829936707538)

3. HU: Como cardiólogo, quiero una aplicación que me permita introducir imágenes en
diversos formatos para poder aplicar diversos tipos de filtros. 
![HU3b](https://github.com/LucasApaCode/GRP-MODODIABLO-2024-PROYINF/assets/117328913/9e59e5e1-4ae9-4df2-8a34-21f8097b0c55)

4. HU: Como tecnólogo médico, quiero aplicar el filtro de contraste a una imagen cardiaca
para mejorar la visualización de tejidos y estructuras específicas.
![HU4](https://github.com/LucasApaCode/GRP-MODODIABLO-2024-PROYINF/assets/117328913/c3ca5810-e86d-47ed-886b-752692395c98)

Explicación:
En todos los Diagramas de Secuencia, interactúan parte de las entidades modeladas en el Modelo de Dominio. Aquellas que están presentes dentro de cada Diagrama de Secuencia son las nombradas en cada HU. Respecto del boundary Interfaz, este se añade como elemento intermediario entre las entidades de especialistas clínicos (Tecnólogo Médico, Cardiólogo, etc) e Imagen, ya que es el objeto que permite la transferencia y transformación de datos entre las entidades anteriores. 