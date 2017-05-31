Nota: todos estos eventos tanto envían como reciben los datos, depende de si esta en una llamada on o una emit, cada uno de los siguientes apéndices se corresponde con cada uno de los ficheros JavaScript donde se hace el emit. 
# servidor.js 
cambiar-estado-persiana: envía el ultimo estado de la persiana. 

cambiar-estado-ac: envía el ultimo estado del aire acondicionado. 

ultima-temperatura: envía la ultima temperatura registrada. 

ultima-luminosidad: envía la ultima luminosidad registrada. 

luminosidad-historico-sensor: envía todas las luminosidades. 

temperatura-historico-sensor: envía todas las temperaturas. 

estado-historico-persiana: envía todos los estados de la persiana. 

estado-historico-ac: envía todos los estados del a/c. 

cambiar-estado-persiana: envía que la persiana debe de ser cerrada para bajar la temperatura y luminosidad. ( el agente envía la alerta de temperatura y luminosidad y el servidor manda la orden de bajar la persiana cuando le llega la alerta). 
 
# luminosidad.js 
luminosidad-sensor-actual: envía el estado del sensor de luminosidad. 
# temperatura.js 
temperatura-sensor-actual: envía el estado del sensor de temperatura. 
# agente.js 
alerta-luminosidad: envía una alerta por que la luminosidad esta fuera de los limites. 

alerta-temperatura: envía una alerta por que la temperatura esta fuera de los limites. 

alerta-ultimos-datos: cuando la temperatura y la luminosidad estén fuera de los limites se envia una alerta conjunta. 

# usuarios.js 
usuarios-estado-persiana: envía el estado de como tiene que quedar la persiana. 

usuarios-estado-ac: envía el estado de como tiene que quedar el a/c. 