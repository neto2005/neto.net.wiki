### Paso 1: Verifica la interfaz de red
Primero, identifica el nombre de la interfaz de red con el comando:

```bash
ip a
```

Esto mostrará todas las interfaces de red. Busca la interfaz de red activa, como `eth*`, `enp*`, o similar.

#### Editar el archivo de configuración manualmente

En `AlmaLinux` y otras distribuciones Linux basadas en RHEL, la configuración de red ha evolucionado de usar `ifcfg` (en versiones más antiguas) a usar NetworkManager. Aunque el archivo `ifcfg-*` aún existe, se utiliza principalmente en conjunto con `nmcli o nmtui` para gestionar la configuración de red.

### 1. Ubicación de los Archivos `ifcfg`
Los archivos de configuración de red todavía se encuentran en:
```bash
/etc/sysconfig/network-scripts/
```

Cada archivo `ifcfg-*` corresponde a una interfaz de red específica. Por ejemplo, `ifcfg-enp2` correspondería a la interfaz `enp2`.

### 2. Ejemplo de un Archivo de Configuración `ifcfg`
Un archivo típico `ifcfg` para configurar una interfaz estática se vería así:
```ini
DEVICE=enp2
BOOTPROTO=static
ONBOOT=yes
IPADDR=192.168.1.5
NETMASK=255.255.255.0
GATEWAY=192.168.1.1
DNS1=192.168.1.5
DNS2=8.8.8.8
DNS3=8.8.4.4
```
* 1. `DEVICE=enp2` es el nombre de nuestro adaptador de red.
* 1. `BOOTPROTO=static` indica que la dirección ip a sido configurada manualmente.
* 1. `ONBOOT=yes` indica que la interfaz se inicia cuando el sistema arranque.
* 1. `IPADDR=192.168.1.5` es la dirección ip que se le asigno a la red.
* 1. `NETMASK=255.255.255.0` es la mascara de subred, nos indica que rango red se puede utilizar en este caso seria de 192.168.1.1 a 192.168.1.254.
* 1. `GATEWAY=192.168.1.1` es la puerta de enlace con la que se comunicara a otros dispositivos o redes.
* 1. `DNS 1,2,3` servicios dns, este traduce los nombres de dominio.
***


### 3. Consultar el Estado de las Interfaces
Para verificar el estado de una interfaz:
```bash
nmcli device status
```

### 4. Aplicar Cambios Usando `nmcli`
Para aplicar los cambios de configuración de red, usa `nmcli`, el cliente de línea de comandos de NetworkManager:
```bash
nmcli connection reload
nmcli connection up enp2