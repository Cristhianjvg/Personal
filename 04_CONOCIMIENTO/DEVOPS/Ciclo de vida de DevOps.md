# Ciclo de vida DevOps

## 📅 Fecha: 21/03/2026

## 🧩 Tema:

---

## 🧠 Notas en tiempo real

| Idea clave                                 | Desarrollo rápido                                                                                                                                                                                   |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Desarrollo y operaciones en un solo equipo | El proceso de crear aplicaciones deja de ser de dos equipos separados y pasa a hacer de un solo equipo comuhnicado entre si lo qeu hace que todo el proceso se lo lleve en paralelo y no en cascada |
| Separa el ciclo en 8 fases                 | Separa el ciclo en 8 fases nos permite una mejora continua d ela aplicación asegurandonos de que cada fase se va cumpliendo                                                                         |
| Mejora continua                            | EL ciclo de vida de DevOps ayuda a la mejora continua automatizando muchos proceso dentro de este                                                                                                   |

---

## ⭐ Puntos importantes
- Mejora continua
- 8 etapas del ciclo de vida

---

## ❓ Dudas
- Cuales son las 8 fases del ciclo de vida cual es su orden y que se hace en cada una con ejemplo
	-  **Plan:** se definen requisitos y funcionalidades del sistema.  
		_Ejemplo:_ decidir que la app tendrá login y registro de usuarios.
	- **Code:** se desarrolla el software mediante programación.  
		_Ejemplo:_ programar el módulo de autenticación en el backend.
	- **Build:** se integra el código y se genera una versión ejecutable.  
		_Ejemplo:_ compilar el proyecto automáticamente al hacer push.
	- **Test:** se realizan pruebas para verificar que todo funcione correctamente.  
		_Ejemplo:_ probar que el login valida correctamente usuario y contraseña.
	- **Release:** se prepara la versión final para producción.  
		_Ejemplo:_ crear la versión v1.0 lista para publicar.
	- **Deploy:** se despliega la aplicación en un servidor o nube.  
		_Ejemplo:_ subir la app a un VPS usando Docker.
	- **Operate:** se mantiene el sistema en funcionamiento para los usuarios.  
		_Ejemplo:_ usuarios usando la app diariamente sin interrupciones.
	- **Monitor:** se supervisa el sistema para detectar errores y mejorar.  
		_Ejemplo:_ revisar logs para identificar fallos en el sistema.
- 

---

## 🔗 Conexiones (muy importante)
- [[DevOps]] → automatización del ciclo de desarrollo  
- [[CI/CD]] → parte central del proceso DevOps  
- Docker → usado en despliegue  
- Jenkins → automatiza build, test y deploy  

---

## 🧾 Resumen rápido


## DevOps: Concepto general  
  
DevOps integra los equipos de desarrollo y operaciones para trabajar como un solo equipo, automatizando el proceso de creación, despliegue y mantenimiento de aplicaciones.  
  
## Proceso DevOps  
  
El proceso de desarrollo se organiza en múltiples etapas (generalmente 8), que incluyen:  
  
1. Planificación  
2. Desarrollo  
3. Integración continua  
4. Pruebas  
5. Despliegue continuo  
6. Operación  
7. Monitoreo  
8. Retroalimentación  

**Figura 1. Ciclo DevOps y sus etapas** 
![[Ciclo de DevOps.png|667]]
## Metodologías utilizadas  
  
- Scrum  
- Kanban  
- Agile  
  
## Componentes clave  
  
### Infraestructura como código (IaC)  
Permite gestionar y aprovisionar infraestructura mediante código automatizado.  
  
### Diseño y arquitectura  
Define la estructura del sistema, asegurando escalabilidad y mantenibilidad.  
  
### Implementación y despliegue  
Automatización de la entrega continua de software.  
  
### Mantenimiento y monitoreo  
En DevOps existe monitoreo continuo mediante logs para detectar fallos y mejorar el sistema.  
  
## Objetivo  
  
Lograr mejora continua mediante automatización, retroalimentación constante y colaboración entre equipos.
