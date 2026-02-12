#  STP Root Bridge Hijacker

![Protocol](https://img.shields.io/badge/Protocol-STP_802.1D-blue)
![Type](https://img.shields.io/badge/Attack-Layer2-red)
![Impact](https://img.shields.io/badge/Impact-Critical-red)
![Status](https://img.shields.io/badge/Status-Educational-orange)

Herramienta de manipulación del protocolo Spanning Tree (STP). Genera y transmite Unidades de Datos de Protocolo de Puente (BPDUs) de configuración superior para forzar una recalculación de la topología lógica de la red, permitiendo al atacante posicionarse como el nodo central.

##  Objetivo del Script
Suplantar la identidad del "Root Bridge" (Puente Raíz) de la red. Al inyectar BPDUs con la **Prioridad 0** (la más alta posible) y una dirección MAC numéricamente baja, el atacante obliga al switch a elegir su máquina como el centro de la red, atrayendo el tráfico hacia sí mismo.

##  Topología y Escenario

El ataque se ejecuta en la infraestructura de la **VLAN 2295**.

* **Protocolo:** PVST+ o STP estándar (IEEE 802.1D).
* **Switch Víctima:** Cisco IOU L2 (Prioridad Default 35063).
* **Atacante:** Kali Linux conectado al puerto `Ethernet0/1`.
* **Estado Previo:** El Root Bridge es el propio switch.

<img width="712" height="702" alt="image" src="https://github.com/user-attachments/assets/f1c5bc58-f3e1-4b52-836d-489c3bb0ec33" />


##  Parámetros Técnicos Usados

El script utiliza `Scapy` para construir tramas Ethernet 802.3 con encapsulamiento LLC.

* **MAC Origen (Spoofed):** `00:00:00:00:00:01` (Valor extremadamente bajo para ganar elecciones).
* **Prioridad de Puente (Bridge Priority):** `0` (El estándar es 32768; 0 es invencible).
* **Root ID:** Combinación de Prioridad 0 + MAC Spoofed.
* **Coste de Ruta:** `0`.
* **Frecuencia:** Envío de BPDUs cada 2 segundos (Hello Time estándar).

##  Evidencia de Ejecución

**1. Estado Inicial (Switch Normal):**

<img width="720" height="617" alt="image" src="https://github.com/user-attachments/assets/8378e008-adc1-4a19-889e-8a883a642500" />

> *El Root Bridge tiene prioridad 35063 y una MAC diferente a la del atacante.*

**2. Estado Comprometido (Nuevo Root Bridge):**

<img width="586" height="682" alt="image" src="https://github.com/user-attachments/assets/fec4df2f-36b6-4538-a081-d9dcabad9daf" />

> *Se observa "Root ID Priority 0" y "Address 0000.0000.0001". El puerto del atacante (Et0/1) cambia su rol a 'Root' o 'Designated' con costo 0.*

##  Requisitos

* Python 3.x
* Librería Scapy (`sudo apt install python3-scapy`).
* Acceso a un puerto de switch configurado sin `BPDU Guard`.

##  Medidas de Mitigación

Es imperativo proteger los límites de confianza de la topología STP implementando **Root Guard** y **BPDU Guard** en los switches de acceso.

**1. BPDU Guard (En puertos de usuarios):**
Apaga automáticamente el puerto si recibe paquetes STP, ya que los PCs no deben enviarlos.
```bash
Switch(config)# interface range e0/1-3
Switch(config-if)# spanning-tree bpduguard enable
```

**2. Root Guard (En puertos entre switches):**
Impide que un dispositivo conectado a ese puerto se convierta en Root Bridge.

```bash
Switch(config)# interface e0/1
Switch(config-if)# spanning-tree guard root
```
