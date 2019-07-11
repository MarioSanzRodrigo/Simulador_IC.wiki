**Funcionamiento Escenario 3. Uso inicial:**

1. Acceder a la carpeta Interfaz_Control
> cd /Simulador_IC/Herramienta/Interfaz_Control
2. Lanzar con python3 el fichero .py
> python3 interfaz_ELK.py
3. Inicializar el escenario selecionado
> Iniciar Escenario 3
4. Introducir contraseña root en la terminal

 ![alt text](https://github.com/MarioSanzRodrigo/Simulador_IC/blob/master/Capturas/Escenario3.png)
 
**Visual del escenario 3 a traves del gestor de contenedores**

 ![alt text](https://github.com/MarioSanzRodrigo/Simulador_IC/blob/master/Capturas/portainer_escenario3.png)

Interfaces Web de los elementos SIEM:

- Interfaz Http Kibana http://localhost:5601 \
- Interfaz Http ElasticSearch http://localhost:9200 \
- Interfaz Http Kibana via Nginx http://localhost:8080

Suricata IDS:

- Funcionamiento en modo host, escuchando en la interfaz docker creada para la red privada donde se alojan todos los contenedores "br-xxxxxxxxx"
- Acceso al interior del contenedor suricata_es3
> docker exec -it suricata_es3 bash

Simulador DNP3 Client [Windows VirtualBox]
1. Acceso al interior de máquina virtual
2. Selección del cliente FreyrSCADA DNP
 ![alt text](https://github.com/MarioSanzRodrigo/Simulador_IC/blob/master/Capturas/DNP3Client.png)

1. Acceso al interior de máquina virtual

Simulador DNP3 Master [Windows VirtualBox]
1. Acceso al interior de la máquina virtual
2. Selección del cliente FreyrSCADA DNP

 ![alt text](https://github.com/MarioSanzRodrigo/Simulador_IC/blob/master/Capturas/DNP3_Server.png)
 ![alt text](https://github.com/MarioSanzRodrigo/Simulador_IC/blob/master/Capturas/DNP3_Server2.png)
