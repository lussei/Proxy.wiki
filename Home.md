PROXY HTTP

Se resolvió a través de una aplicación de consola que basada en el uso de sockets e hilos.
Se dispara un nuevo hilo por cada request que recibe el socket configurado en un puerto X. 
Captura la URL del request y la direcciona hacia el recurso remoto a través de una HttpURLConnection. El resultado de esa llamada es pasado de vuelta al browser a través de un stream conectado al socket que capturó el request. 
Logea los requests y responses a través de todo el flujo completando la info en ProxyLog y mostrando el resultado por consola.

**Como ejecutarlo?**
descargar: https://github.com/lussei/Proxy/blob/master/Proxy.jar
y ejecutar con el siguiente comando por consola: 
java -jar Proxy.jar [puerto]

donde [puerto] es el número de puerto deseado para prestar el servicio de proxy.  

**Como configurar el cliente?**
Configurar consumidor seteando el proxy al host y puerto del equipo que corra la el soft proxy.
En este ejemplo se configura firefox: 
Preferencias->Proxy de red->Configuracion


El resultado del logging de tráfico se ve en la consola donde se ejecuto la app. los request son el tráfico entrante y los results el response del proxy al consumidor.