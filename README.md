# 🕵️ Guía completa de MITRE Caldera (Conexión de dispositivos y simulación de ataques)

## 1. 📝 Introducción
**MITRE Caldera** es una plataforma de **emulación de adversarios** basada en el framework **ATT&CK**, diseñada para:  
- Probar defensas de red.  
- Simular ataques reales contra entornos controlados.  
- Entrenar equipos Blue Team/Red Team.  
- Validar la eficacia de herramientas de seguridad (EDR, SIEM, IDS).  

🔑 **Componentes principales**:
- **Servidor Caldera** → panel web y motor de operaciones.  
- **Agentes (Sandcat, Manx, etc.)** → pequeños binarios que se instalan en las máquinas “víctimas”.  
- **Adversaries** → colecciones de técnicas ATT&CK (ej: APT3, APT29, adversario personalizado).  
- **Operations** → ejecución de un adversario contra uno o varios agentes.  

---

## 2. ⚙️ Instalación del servidor Caldera

### Requisitos
- Ubuntu 20.04/22.04 (recomendado).  
- Python 3.8+ y Git.  
- Opcional: Docker.  

### Instalación rápida
```bash
git clone https://github.com/mitre/caldera.git --recursive
cd caldera
pip3 install -r requirements.txt
python3 server.py --insecure
```

👉 Accede al panel web:  
`http://<IP-CALDERA>:8888`  

Usuario: `admin` | Contraseña: `admin`  

---

## 3. 🌐 Preparar el laboratorio (dispositivos a conectar)

### Entorno mínimo recomendado
- **Servidor Caldera**: Ubuntu (host o VM).  
- **Windows 10 víctima** (VM).  
- **Ubuntu Server víctima** (VM).  
- (Opcional) Dispositivo IoT o Raspberry Pi.  

Todas las máquinas deben estar en la **misma red** (ejemplo: `192.168.1.0/24`).  

---

## 4. 🔌 Conectar dispositivos (instalar agentes)

El **agente Sandcat** es el más usado porque funciona en Windows, Linux y macOS.  

### 4.1 Conectar un Windows 10
Ejecuta en PowerShell con privilegios:
```powershell
iex (iwr http://192.168.1.100:8888/file/sandcat.exe -UseBasicParsing)
```
👉 Donde `192.168.1.100` es la IP del servidor Caldera.  

### 4.2 Conectar un Linux
```bash
curl http://192.168.1.100:8888/file/sandcat.go -o sandcat
chmod +x sandcat
./sandcat -server http://192.168.1.100:8888 -group red
```

### 4.3 Verificar en el panel
En **Agents** deberían aparecer:  
- WIN10-AGENT (Windows 10)  
- LINUX-AGENT (Ubuntu Server)  

---

## 5. 🎯 Crear y lanzar ataques simulados (Operations)

### 5.1 Crear un adversario
1. Menú → **Adversaries → New Adversary**  
2. Selecciona técnicas (ejemplo):  
   - **Discovery** → Enumerar usuarios, procesos, red.  
   - **Credential Access** → Intentar volcado de contraseñas.  
   - **Lateral Movement** → Simulación de movimiento lateral.  
3. Guardar como: `Adversario-Demo`  

---

### 5.2 Lanzar operación contra varios dispositivos
1. Menú → **Operations → New Operation**  
2. Configuración:  
   - **Name**: `Demo-Multidispositivo`  
   - **Adversary**: `Adversario-Demo`  
   - **Agents**: seleccionar Windows + Linux.  
   - **Planner**: `atomic`.  
3. Clic en **Start**.  

👉 Ahora Caldera ejecutará ataques reales contra las máquinas conectadas.  

---

## 6. 🧨 Ejemplos de ataques simulados

### Ejemplo 1: Reconocimiento de red
- Comando ejecutado en Windows:
  ```powershell
  ipconfig /all
  ```
- Comando ejecutado en Linux:
  ```bash
  ifconfig
  ```
- Resultado: Caldera recoge la información de red de ambas máquinas.  

---

### Ejemplo 2: Enumeración de usuarios
- Windows:
  ```powershell
  net user
  ```
- Linux:
  ```bash
  cat /etc/passwd
  ```
- Resultado: lista de usuarios locales, útil para movimientos laterales.  

---

### Ejemplo 3: Persistencia simulada
- Crear una clave de inicio en Windows (simulación de malware persistente).  
- Crear un cronjob en Linux.  

---

### Ejemplo 4: Movimiento lateral (si hay credenciales)
- Intento de conectarse vía SMB/WinRM en Windows.  
- Intento de conectarse vía SSH en Linux.  

---

## 7. 📊 Analizar resultados

En **Operations → Reports** podrás ver:  
- Qué técnicas fueron exitosas.  
- Qué defensas fallaron o detectaron algo.  
- Evidencias:  
  - Usuarios extraídos.  
  - Archivos creados.  
  - Conexiones de red detectadas.  

---

## 8. 🔌 Plugins recomendados

- **Sandcat** → agente principal.  
- **Stockpile** → colección de TTPs.  
- **Atomic** → pruebas rápidas.  
- **Manx** → C2 interactivo.  
- **SSL** → asegurar el tráfico con TLS.  

---

## 9. 🛡️ Buenas prácticas

- **Nunca** ejecutes en producción sin autorización.  
- Usa **máquinas virtuales** con snapshots.  
- Integra Caldera con SIEM/EDR para validar detecciones.  
- Documenta cada operación (ejemplo: “simulación de APT3 contra Windows 10”).  

---

## 🔥 Caso práctico: Simulación APT3

MITRE incluye perfiles de APTs.  

1. Menú → **Adversaries → APT3**.  
2. Crear operación con APT3 contra un agente Windows.  
3. Observar cómo se ejecutan:  
   - Reconocimiento.  
   - Exfiltración.  
   - Intentos de persistencia.  

👉 Ideal para entrenar defensores.  

---

## 📚 Recursos útiles

- [Repositorio oficial Caldera](https://github.com/mitre/caldera)  
- [Documentación oficial](https://caldera.readthedocs.io/)  
- [MITRE ATT&CK](https://attack.mitre.org/)  

---

✅ Con esta guía puedes:  
- Instalar Caldera.  
- Conectar **dispositivos Windows, Linux y IoT**.  
- Simular ataques reales con adversarios basados en ATT&CK.  
- Analizar resultados y validar defensas.  
