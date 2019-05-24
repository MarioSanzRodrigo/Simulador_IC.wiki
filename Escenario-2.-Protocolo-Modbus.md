**Funcionamiento Escenario 2. Uso inicial:**

1. Acceder a la carpeta Interfaz_Control
> cd /Simulador_IC/Herramienta/Interfaz_Control
2. Lanzar con python3 el fichero .py
> python3 interfaz_ELK.py
3. Inicializar el escenario selecionado
> Iniciar Escenario 2
4. Introducir contraseña root en la terminal

 ![alt text](https://github.com/MarioSanzRodrigo/Simulador_IC/blob/master/Capturas/Escenario2.png)
 
**Visual del escenario 2 a traves del gestor de contenedores**

 ![alt text](https://github.com/MarioSanzRodrigo/Simulador_IC/blob/master/Capturas/portainer_escenario2.png)

Interfaces Web de los elementos SIEM:

- Interfaz Http Kibana http://localhost:5601 o http://192.168.1.30:5601 \
- Interfaz Http ElasticSearch http://localhost:9200 o http://192.168.1.10:9200 \
- Interfaz Http Kibana via Nginx http://localhost:8080

Suricata IDS:

- Funcionamiento en modo host, escuchando en la interfaz docker creada para la red privada donde se alojan todos los contenedores "br-xxxxxxxxx"
- Acceso al interior del contenedor suricata_es2
> docker exec -it suricata_es2 bash

Simulador modbus_slave

1. Acceso al interior del contenedor modbus_slave_es2
> docker exec -it modbus_slave_es2 bash
2. Acceso al path modbus_simulator para ejecutar el cliente
> cd /home/admin/modbus_simulator
3. Ejecutar ./mbtcp_slv PORT
> ./mbtcp_slv 504
4. Introducir nuevo identificador
> Enter Unit ID : 01
5. Seleccionar el tipo de nodo:
> 1   Coil Status \
> 2   Input Status \
> 3   Holding Registers \
> 4   Input Registers 
6. Fijar la direccion de inicio
> Set Start addr (start from 0): 
7. Fijar la longitud de datos
> Set Data Length: 20
8. Se queda a la escucha para realizar la conexion desde modbus_master_es2

Simulador modbus_master:

1. Acceso al interior del contenedor modbus_master_es2
> docker exec -it modbus_master_es2 bash
2. Acceso al path modbus_simulator para ejecutar el cliente
> cd /home/admin/modbus_simulator
3. Ejecutar ./mbtcp_mstr IP_SLAVE PORT
> ./mbtcp_mstr 192.168.1.80 504
4. Introducir identificador
> Enter Unit ID :
5. Seleccionar el tipo de funcion a realizar
> Function code : \
> 1		Read Coil Status \
> 2		Read Input Status \
> 3		Read Holding Register \
> 4		Read Input Register \
> 5		Force Single Coil \
> 6		Preset Single Register \
> 15	Force multi-Coil \
> 16	Preset multi-Register 
6. Fijar la direccion de inicio
> Set Start addr (start from 0): 
7. Fijar la longitud de datos
> Set Data Length: 20
8. Fijar el delay entre mensajes (segundos)
> Setup delay between each command (seconds): 
9. Conexion establecida entre modbus_master_es2 y modbus_slave_es2