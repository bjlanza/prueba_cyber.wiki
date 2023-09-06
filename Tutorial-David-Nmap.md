¡Hola gente!  
¿Como lo llevas? ahora que llega el calor, apetece romper cosas, ¿verdad? Parece que te gusta mucho eso de hacking ético y descubrir vulnerabilidades del sistema al que intentas entrar. Pues te voy a satisfacer con el siguiente post. ¿Te animas? Al lío.  



 Ya sabes por donde empezamos, a que sí, pero por si acaso te lo recuerdo. Abrimos una terminal y ejecutamos Nmap:  
``` bash
nmap -T4 -O -A -p- --reason IP
```   
Una vez haya terminado podemos ver el resultado. Ahora vamos a instalarnos una herramienta de escaneo. Estoy hablando de [Nessus](https://es-la.tenable.com/products/nessus). Desde su web oficial la podemos descargar.  


Para instalarlo ejecutamos el comando: "dpkg -i paquete.deb" y para iniciarlo:  
"/etc/init.d/nessusd start"  y para ir al escaner: "https://localhost:8834". Hay que ser paciente porque tarda un poquito en arrancar.  




Nessus es una herramienta gráfica y bastante intuitiva. Una vez terminado el scan, tenemos que ver algo parecido a esto. Da gustico visual, ¿a que sí? Bueno pues continuamos con el escaneo de nmap, este lo dejamos para después o de consulta. Ahora buscamos vulnerabilidades con metasploit, sino te acuerdas por donde empezar pásate por el siguiente [enlace](https://davidmartinezruiz.blogspot.com/2020/01/comandos-metasploit.html).  




Pues ya tendríamos acceso root a la máquina. Puedes dar una vuelta y ver hasta donde puedes entrar y ver los archivos que tiene. Para volver a metasploit tienes que poner "exit" y para resetear para lanzar un nuevo ataque "back". 
Muy a mi pesar tengo que dejar de escribir en el blog, no es una despedida, es un hasta luego. Espero que te hayas divertido tanto como yo. .
