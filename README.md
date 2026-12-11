# Proyecto Final – Fundamentos de Enrutamiento

**Matrícula:** 20260567  
**Institución:** ITLA  
**Proyecto:** Configuración de infraestructura de red empresarial

## Etapa 1 – Diseño y direccionamiento IP

### Diseño

En esta primera etapa se organizó la topología de red y se realizó el direccionamiento IP utilizando los últimos cuatro dígitos de la matrícula (0567), siguiendo las indicaciones del proyecto.

Se calcularon las subredes mediante VLSM, considerando la cantidad de dispositivos que necesitaría cada segmento de red y las conexiones punto a punto entre los equipos.

### VLAN y direccionamiento

Se establecieron las siguientes VLAN y sus respectivas redes:

| VLAN | Nombre lógico | Subred | Gateway |
|---|---|---|---|
| 2 | Servidores | 5.67.74.128/25 | 5.67.74.129 |
| 3 | Empleados | 5.67.74.0/25 | 5.67.74.1 |
| 4 | Finanzas | 5.67.75.0/27 | 5.67.75.1 |
| 5 | TI | 5.67.75.64/27 | 5.67.75.65 |
| 6 | WIFI | 5.67.72.0/23 | 5.67.72.1 |
| 7 | Nativa | Sin SVI de usuario | — |
| 300 | Docentes/Estudiantes | 5.67.64.0/21 | 5.67.64.1 (HSRP) |
| 500 | Académicos | 5.67.75.32/27 | 5.67.75.33 (HSRP) |
| 999 | Administración/Nativa | 5.67.75.112/28 | 5.67.75.113 (HSRP) |

### Enlaces punto a punto

Se utilizaron las siguientes redes para las conexiones entre routers y el switch multicapa:

| Conexión | Subred |
|---|---|
| R3-DHCP – SMC1 | 5.67.75.96/30 |
| R3-DHCP – R1 | 5.67.75.100/30 |
| R3-DHCP – R2 | 5.67.75.104/30 |

## Etapa 2 – Configuración de conmutación

### Configuración de SMC1

Se configuró el switch multicapa SMC1, estableciendo su hostname, banner de advertencia y acceso administrativo mediante SSH.

Posteriormente, se crearon las VLAN 2, 3, 4, 5, 6 y 7, y se asignaron las direcciones IP correspondientes a sus interfaces virtuales SVI.

Se habilitó el enrutamiento entre VLAN mediante `ip routing` y se configuraron las direcciones auxiliares DHCP mediante `ip helper-address` para permitir que las solicitudes de los clientes llegaran al servidor R3-DHCP.

También se configuraron los enlaces troncales y EtherChannel mediante LACP, utilizando el grupo 2 para la conexión con SW3.

### Configuración de SW1 y SW2

Se crearon las VLAN 300, 500 y 999, correspondientes a Docentes/Estudiantes, Académicos y Administración/Nativa.

Se configuraron los enlaces troncales con VLAN nativa 999 y se estableció la agregación de enlaces mediante LACP, utilizando el grupo 1 para la conexión entre SW1 y SW2.

En SW2 se configuró Spanning Tree para que asumiera el rol de puente raíz de las VLAN 300, 500 y 999.

También se asignaron los puertos de acceso correspondientes y se implementaron mecanismos de seguridad en las interfaces.

### Configuración de SW3

Se crearon las VLAN 2, 3, 4, 5, 6 y 7.

Se asignaron los puertos de acceso de acuerdo con las redes de Servidores, Empleados, Finanzas y TI.

Se configuraron los enlaces troncales y LACP mediante el grupo 2, utilizando las interfaces GigabitEthernet0/1 y GigabitEthernet0/2 para la conexión hacia SMC1.

### Configuración de SW4

Se crearon las VLAN 6 (WIFI) y 7 (Nativa).

Se configuró el enlace troncal hacia SMC1 y se asignaron los puertos de acceso correspondientes a la red inalámbrica.

Los puertos Fa0/2 y Fa0/3 se utilizaron para conectar AP-BIBLIOTECA y AP-LOBBY, respectivamente.

También se configuró DHCP Snooping para la VLAN inalámbrica y se aplicaron medidas de seguridad en los puertos de acceso.

## Etapa 3 – Enrutamiento y redundancia

### Configuración de R1 y R2

Se configuraron las interfaces físicas y subinterfaces de los routers R1 y R2, utilizando encapsulación 802.1Q para las VLAN 300, 500 y 999.

Se implementó HSRP para proporcionar redundancia de gateway y mantener la comunicación de las redes en caso de pérdida de conectividad con uno de los routers.

R1 se configuró con prioridad 100, mientras que R2 recibió prioridad 110 y el comando `preempt`, estableciendo a R2 como router activo para las tres VLAN.

También se configuraron las rutas estáticas predeterminadas hacia R3-DHCP.

### Configuración de R3-DHCP

Se configuraron las interfaces de conexión hacia SMC1, R1, R2 e ISP, utilizando las direcciones IP correspondientes al direccionamiento establecido.

Se crearon los pools DHCP para las VLAN 2, 3, 4, 5, 6, 300 y 500.

Cada pool recibió su respectiva dirección de red, gateway, DNS y direcciones excluidas para evitar conflictos de direccionamiento.

También se configuró la opción 43 de DHCP para anunciar la dirección del controlador inalámbrico WLC: 5.67.72.2.

Finalmente, se incorporaron las rutas estáticas necesarias para alcanzar las distintas redes de la topología y la ruta predeterminada hacia el ISP.

### Configuración del ISP

Se configuraron las interfaces de conexión hacia R3-DHCP y la red externa.

Se estableció una ruta estática de retorno hacia las redes internas para permitir la comunicación entre la infraestructura empresarial y el ISP.

## Etapa 4 – Seguridad de la infraestructura

Se implementaron diferentes mecanismos de seguridad en los switches, de acuerdo con los requisitos del proyecto.

Entre las configuraciones realizadas se encuentran:

- Port Security para controlar las direcciones MAC permitidas en los puertos.
- Máximo de dos direcciones MAC por puerto.
- Modo de violación Shutdown.
- Aprendizaje de direcciones MAC mediante Sticky.
- Spanning Tree PortFast y BPDU Guard en los puertos de acceso.
- DHCP Snooping para controlar los mensajes DHCP.
- Dynamic ARP Inspection para la protección contra ataques de suplantación ARP.
- Configuración de interfaces confiables para los enlaces correspondientes.

Estas medidas se aplicaron en los dispositivos y las VLAN correspondientes según la topología.

## Etapa 5 – Configuración de servidores

Se asignaron direcciones IP estáticas a los tres servidores internos desde Desktop → IP Configuration.

| Servidor | Dirección IP | Función |
|---|---|---|
| Server-PT MAIL | 5.67.74.130 | Servidor de correo |
| Server-PT DNS-WEB_INTRANET | 5.67.74.131 | Servidor DNS y Web |
| Server-PT FTP | 5.67.74.132 | Servidor FTP |

Los tres servidores utilizan la máscara 255.255.255.128, gateway 5.67.74.129 y DNS 5.67.74.131.

## Etapa 6 – Configuración de redes inalámbricas

Se configuró el controlador inalámbrico WLC-3504 mediante su interfaz de administración web.

Se establecieron los siguientes parámetros de administración:

| Parámetro | Valor |
|---|---|
| Dirección IP | 5.67.72.2 |
| Máscara | 255.255.254.0 |
| Gateway | 5.67.72.1 |
| DNS | 5.67.74.131 |

Posteriormente, se crearon los tres perfiles de redes inalámbricas solicitados en el proyecto.

| ID | Perfil | SSID | Seguridad |
|---|---|---|---|
| 1 | Corporativos | Corporativos | WPA2-Personal |
| 2 | Biblioteca | Biblioteca | WPA2-Personal |
| 3 | Campus | Campus | WPA2-Personal |

Se habilitaron los tres perfiles y se estableció la contraseña Cisco123 para la autenticación inalámbrica mediante WPA2-Personal.

## Etapa 7 – Configuración de grupos de puntos de acceso

Se crearon dos grupos de puntos de acceso en el WLC para distribuir los perfiles inalámbricos según las instrucciones del proyecto.

### GRUPO-BIBLIOTECA

Se creó este grupo para AP-BIBLIOTECA, asignándole los siguientes perfiles:

- Corporativos.
- Biblioteca.

### GRUPO-LOBBY

Se creó este grupo para AP-LOBBY, asignándole los siguientes perfiles:

- Corporativos.
- Campus.

De esta manera, el perfil Corporativos está disponible en ambos puntos de acceso, mientras que Biblioteca y Campus se distribuyen de acuerdo con el punto de acceso correspondiente.

## Etapa 8 – Pruebas de conectividad

Se realizaron pruebas de conectividad utilizando el comando `ping` desde equipos pertenecientes a diferentes VLAN.

Estas pruebas permitieron comprobar la comunicación entre redes y verificar el funcionamiento del enrutamiento entre VLAN.

También se comprobó la conectividad desde PC-PT Empleado2 hacia la dirección de administración del WLC (5.67.72.2).

En el controlador inalámbrico se verificó que los dos puntos de acceso aparecieran conectados y con sus radios operativas.

## Conclusión

Se desarrolló la infraestructura de red empresarial mediante la configuración de switches, routers, VLAN, direccionamiento IP, enrutamiento estático, HSRP, LACP y mecanismos de seguridad.

También se configuraron los servidores internos, el controlador inalámbrico WLC-3504, los tres perfiles WLAN y los grupos de puntos de acceso.
