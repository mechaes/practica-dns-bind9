# Configuración de Servidor DNS con BIND9 y Docker

Este proyecto consiste en la implementación de un servidor DNS funcional utilizando **BIND9** dentro de un entorno contenedorizado con **Docker Compose**. La práctica incluye la configuración de zonas de resolución directa e inversa, gestión de ACLs y políticas de recursión.

## 🚀 Estructura del Proyecto

```text
practica-dns-bind9/
├─ docker-compose.yml    # Definición de servicios (DNS y Web)
├─ bind/
│  ├─ named.conf         # Archivo de configuración principal
│  ├─ named.conf.options # ACLs y configuración de recursión
│  ├─ named.conf.local   # Declaración de zonas directa e inversa
│  └─ zones/
│     ├─ db.deaw.es      # Archivo de zona directa (deaw.es)
│     └─ db.172.20.0     # Archivo de zona inversa (red 172.20.0.0/24)
└─ README.md
```
🛠️ Tecnologías Utilizadas
Linux Mint (SO Host)

Docker & Docker Compose

BIND9 (Servidor DNS)

Nginx (Servidor Web de prueba)

⚙️ Configuración Destacada
Docker Compose
Se han desplegado dos servicios en una red personalizada (dnsnet con subred 172.20.0.0/24):

Servidor DNS (BIND9): IP fija 172.20.0.2.

Servidor Web (Nginx): IP fija 172.20.0.10 bajo el nombre juicy.deaw.es.

Seguridad y Recursión
Se ha configurado una lista de control de acceso (ACL) para permitir consultas recursivas únicamente a la red interna y a localhost, previniendo el uso del servidor como vector de ataque externo.

🔍 Comprobaciones de Funcionamiento
Para verificar la correcta configuración, se realizaron las siguientes pruebas:

Sintaxis de configuración:

Bash
docker exec -it dns-bind9 named-checkconf
docker exec -it dns-bind9 named-checkzone deaw.es /etc/bind/zones/db.deaw.es
Resolución Directa:

Bash
dig @127.0.0.1 juicy.deaw.es +short
# Resultado esperado: 172.20.0.10
Resolución Inversa:

Bash
dig @127.0.0.1 -x 172.20.0.10 +short
# Resultado esperado: juicy.deaw.es.
📝 Autor
Nombre: Juanjo

Repositorio: mechaes/practica-dns-bind9


---

### ¿Cómo subirlo a GitHub?
Como ya tienes la URL corregida, haz esto en tu terminal:

1. `nano README.md` (pega el texto de arriba, guarda y sal).
2. `git add README.md`
3. `git commit -m "Añadido README explicativo"`
4. `git push origin main`

¡Con esto ya tienes el repositorio de 10! ¿Quieres que te ayude con algo más para el PDF?
