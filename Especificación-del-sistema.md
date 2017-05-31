La arquitectura utilizada es la siguiente, hay dos sensores (falsos, ya que los valores que recoge se le pasan a mano en un html), uno es de temperatura y el otro de luminosidad. Los sensores se encuentran en una habitación con una persiana y ventana y un a/c.
 
Los datos que se indican llegan a un servidor que los guarda en una base de datos mongodb y también son enviados a un agente que se encarga de cerrar la persiana si la temperatura esta por encima de lo normal. 

También se envían a los usuarios que desde su pagina de html pueden ver el estado y alertas en caso de que la temperatura y la luminosidad estén fuera de unos limites, también pueden modificar el estado de la persiana y del a/c. 