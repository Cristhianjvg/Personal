# 🎓 Redes y seguridad en Kubernetes


---

## 🧠 Notas en tiempo real

En esta clase

| Concepto (teoría)         | Equivalente en AWS                                                                                                                                                                                                      |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| comunicación entre pods   | pods grupos de contenedores efimeros                                                                                                                                                                                    |
|                           | un cluster tiene unica suberd pods comunican sn restricciones                                                                                                                                                           |
|                           | subred pods no acceible desde exterior                                                                                                                                                                                  |
| acceso a las aplicaicones |                                                                                                                                                                                                                         |
| services                  | ofrece acceso permanente pods volátiles<br>lcusterip: defecto ip interna cluste<br>NodePort: mapea puerto nodo fisico pod<br>loadBalancer: implementación balanceador carga nativos proveedor nube                      |
| ingress                   | acceso publico unica ip externa<br>unico ingress redigir petiicon multiples servicios<br>soportan conexione TLS                                                                                                         |
| segguridad                |                                                                                                                                                                                                                         |
| networkPolicy             | limitan comuniación entre pods<br>reglas de entrada y salida<br>origen y destino pueden ser pods, namespace y direcciones IP                                                                                            |
| RBAC                      | autorización API Kubernetes<br>role y clusterRoles reglas base acciones tipos recursos<br>roleBindings y clusterRoleBIngings asocian roles cuentas usuarios y servicios                                                 |
| POD - plantillas YAML     | apiVersion: v1 <br>kind: Pod<br>metadata:<br> name: bastion <br> labels:<br>  app: admin <br>  spec: <br>   containers: <br>   - image: debian:buster-slim <br>     name: bastion-pod<br>	 args: ['sleep', 'infinity' ] |
| PODs                      | ![[PODs.png]]                                                                                                                                                                                                           |



![[Administracion de redes y seguridad en kubernetes.png|605]]

![[Ejemplo seguridad y redes Kubernetes.png]]

---

## 🔹 Conclusiones

La p

---

## ⭐ Puntos importantes

- N

---

## ❓ Dudas

- ¿C

---

## 🔗 Conexiones (muy importante)

* 

---

## 🧾 Resumen rápido

