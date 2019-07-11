**Funcionamiento Escenario 4. Uso inicial:**

1. Acceder a la carpeta Interfaz_Control
> cd /Simulador_IC/Herramienta/Interfaz_Control
2. Lanzar con python3 el fichero .py
> python3 interfaz_ELK.py
3. Inicializar el escenario selecionado
> Iniciar Escenario 4
4. Introducir contraseña root en la terminal
5. A través de la terminal se va preguntando al usuario que tipo de escenario quiere configurar. Dinámicamente se va generando un fichero Docker-compose.yml que recoge toda la configuración del escenario. 

 ![alt text](https://github.com/MarioSanzRodrigo/Simulador_IC/blob/master/Capturas/Escenario4.png)
 
**Visual del escenario 4 a traves del gestor de contenedores**

Interfaces Web de los elementos SIEM:

- Interfaz Http Kibana http://localhost:5601 \
- Interfaz Http ElasticSearch http://localhost:9200 \
- Interfaz Http Kibana via Nginx http://localhost:8080

Suricata IDS:

- Funcionamiento en modo host, escuchando en la interfaz docker creada para la red privada donde se alojan todos los contenedores "br-xxxxxxxxx"
- Acceso al interior del contenedor suricata_es2
> docker exec -it suricata_es2 bash
