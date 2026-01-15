# Proyecto de Reconocimiento de Pentesting en Sitio Web Vulnerable

<!-- hide -->

> By [@rosinni](https://github.com/rosinni) and [other contributors](https://github.com/4GeeksAcademy/pentesting-reconnaissance-vulnerable-website-project/graphs/contributors) at [4Geeks Academy](https://4geeksacademy.co/)

[![build by developers](https://img.shields.io/badge/build_by-Developers-blue)](https://4geeks.com)
[![build by developers](https://img.shields.io/twitter/follow/4geeksacademy?style=social&logo=twitter)](https://twitter.com/4geeksacademy)

_These instructions are [available in english](https://github.com/breatheco-de/pentesting-reconnaissance-vulnerable-website-project/blob/main/README.md)_

<!-- endhide -->

## 🌱 ¿Cómo empezar este proyecto?

¡No clones este repositorio! solo sigue las intrucciones.

Este ejercicio tiene como objetivo enseñar a los estudiantes a realizar la fase de reconocimiento en un sitio web vulnerable (bWAPP en BeeBox VM).

### Requisitos

- bWAPP en BeeBox VM (usa la que hicimos en proyectos previos).
- Kali Linux (máquina atacante).
- Asegurarse de tener una red configurada en Modo Puente (Bridged Networking) para que BeeBox y tu máquina atacante puedan comunicarse.

### Herrramientas necesarias

- nslookup
- whois
- Sublist3r
- Nikto
- Gobuster
- Dirb
- SecLists repo por Daniel Miessler

## 📝 Instrucciones

### Paso 1: Enumeración de servicios:

- [ ] Escaneo de red: Usar nmap para identificar la dirección IP de BeeBox VM.
  ```sh
  nmap -sn 192.168.1.0/24
  ```
- [ ] Identificación de servicios y puertos: Realizar un escaneo de puertos y servicios con nmap.
  ```sh
  nmap -sV -p- <IP_de_BeeBox>
  ```

### Paso 2: Recolección de información sobre el dominio:

- [ ] Uso de nslookup:
  ```sh
  nslookup <IP_de_BeeBox>
  ```
- [ ] Uso de whois:
  ```sh
  whois <IP_de_BeeBox>
  ```

### Paso 3: Escaneo de vulnerabilidades:

- [ ] UUso de Nikto:
  ```sh
  nikto -h <IP_de_BeeBox>
  ```

### Paso 4: Fuerza bruta en directorios y archivos:

- [ ] Uso de Gobuster:
  ```sh
  gobuster dir -u http://<IP_de_BeeBox> -w /path/to/SecLists/Discovery/Web-Content/common.txt
  ```
- [ ] Uso de Dirb:
  ```sh
  dirb http://<IP_de_BeeBox> /path/to/SecLists/Discovery/Web-Content/common.txt
  ```

### Paso 5: Reporte de Reconocimiento:

- [ ] Resumen del entorno:

  - Descripción de la configuración de BeeBox VM
  - Herramientas utilizadas

- [ ] Resultados del escaneo de red:

  - Direcciones IP identificadas

- [ ] Resultados de enumeración de servicios:

  - Puertos y servicios encontrados

- [ ] Información del dominio:

  - Resultados de nslookup y whois

- [ ] Subdominios encontrados:

  - Resultados de Sublist3r

- [ ] Vulnerabilidades identificadas:

  - Resultados de Nikto

- [ ] Directorios y archivos encontrados:

  - Resultados de Gobuster y Dirb

- [ ] Análisis y conclusiones:
  - Discusión sobre los hallazgos más relevantes
  - Identificación de posibles vectores de ataque para la siguiente fase del pentesting

### Entrega

- [ ] Informe detallado en formato PDF con todos los resultados y análisis:
  - Capturas de pantalla de los comandos y resultados relevantes
  - Cualquier script personalizado o comandos adicionales utilizados durante el proceso

### Recomendaciones

- Documentar cada paso y resultado con capturas de pantalla y descripciones detalladas.
- Utilizar una estructura clara y organizada para el informe final.
- Asegurarse de tener los permisos necesarios para realizar pruebas de pentesting en el entorno configurado.
