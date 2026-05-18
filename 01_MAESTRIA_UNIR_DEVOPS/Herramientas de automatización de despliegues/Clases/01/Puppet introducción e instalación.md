# Que es puppet
Puppet es un framework que incluye herramientas para la gestión de la configuración de los sistemas informáticos
Es una herrmaienta de gestipon de la configuración, ejecutada en un arquitectura cliente-servidor, tambien se puede ejecutar stand-alone.
Es capaz de gestionar la configuración de servidores basatados en UNIX y linux, así como servidores basados en microsof window 
Es utilizado habitualmente para la gestión a lo largo de todo el ciclo de vida de las maquinas
tres componente básicos:
* Despliegue
* Lenguaje de configuración y capa de abstracción de recursos
* Capa transaccional
## Componentes básicos
### Despliegue
* Modelo Cliente-servidor: el servidor (Puppet Master) se conecta con los clientes que se ejecutan en las maquinas (agente) y el propio host se define como un nodo.
* Puppet se ejecuta en el servidor y se almacen ala configuración necesaria y los agentes se conectan con ssl
* Cada agente puede ejecutar como un proceso daemon o manualmente

### Lenguaje de configuración y capa de abstracción
puppet cuenta con un legnauje declarativo para definir lso distintos elemenots de la configuración, denominados recurso. Se declara el estado deseado de la configuración.
#### Lenguaje de configuración Puppet
* Configuración de recursos: Un recurso está compueto por un tipo que indica la clase de recurso, un itutlo que especifica el nombre del recurso y una serie de atributos que son los valores que definen el estado del recurso*
![[sintaxis de puppet.png]]
#### Capa de abstracción
* Puppet se encargar del como
* Mediante facter se devuelva la infroamción sobre cada agente
* Puppet despues de la ejecución reportara al master el resultado
#### Capa transaccional
* Una transaccion en puppet del proceso de configuración de una máquina es: interpretación y compilación, transmisión de la configuración compilada a cada agente, aplicacion de la configruación en cada agente e informe del resultado a puppet master

# Configuración de puppet
Los fichero par ala ocnfiguración con manifests con extensión .pp
site.pp contiene las maquinas a gestionar y us configuración y se almacena e n/etc/puppet/amnifests
Puppet master escucha en el puerto TCP 8140 que debe estar abierto a los clientes