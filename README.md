# 🔍 Port Scanner - Escáner de Puertos TCP

Un escáner de puertos educativo desarrollado en Python para aprender sobre redes, sockets y programación de sistemas.

## 📚 Propósito Educativo

Este proyecto está diseñado como una herramienta de aprendizaje para entender:

- **Comunicación en Red**: Cómo funcionan los sockets TCP/IP
- **Programación de Sistemas**: Interacción con el sistema operativo
- **Manejo de Errores**: Gestión robusta de excepciones
- **Estructura de Código**: Programación modular y organizada

## 🎯 ¿Qué Hace?

El escáner realiza las siguientes operaciones fundamentales:

1. **Escaneo Básico**: Verifica si un puerto específico está abierto o cerrado
2. **Resolución DNS**: Convierte nombres de dominio a direcciones IP
3. **Detección de Estados**: Identifica puertos abiertos, cerrados o filtrados
4. **Reporte Claro**: Muestra resultados de forma comprensible

## 🏗️ Arquitectura del Proyecto

### Estructura Actual
```
port_scanner/
├── main.py           # Programa principal con escaneo básico
└── README.md         # Documentación del proyecto
```

### Componentes del Código

#### `main.py` - El Motor Principal
- **`scan_port(target, port)`**: Función central de escaneo
- **`validate_port(port_str)`**: Validación de entrada de puertos
- **`validate_target(target)`**: Validación de objetivos
- **`main()`**: Orquestador del programa
- **Punto de entrada**: `if __name__ == "__main__"`

## 🔍 Conceptos Aprendidos

### Fundamentos de Redes
- **Sockets**: Comunicación TCP/IP a bajo nivel
- **Puertos**: Puntos de comunicación en redes (1-65535)
- **Protocolos**: TCP vs UDP
- **DNS**: Resolución de nombres de dominio

### Conceptos de Programación
- **Constructores vs Literales**: `socket.socket()` vs `[1,2,3]`
- **Manejo de Excepciones**: `try-except-finally`
- **Gestión de Recursos**: Liberación sistemática de sockets
- **Validación de Entrada**: Datos seguros y confiables
- **Modularidad**: Código organizado y reutilizable

### Técnicas Específicas
- **Timeouts**: Evitar bloqueos indefinidos
- **Códigos de Retorno**: `connect_ex()` vs `connect()`
- **Estados de Puerto**: Abierto, cerrado, filtrado, timeout

## 🚀 Cómo Usar

### Requisitos
- Python 3.6+
- Conexión a internet (para pruebas externas)

### Instalación
```bash
git clone <repositorio>
cd port_scanner
```

### Ejecución
```bash
python3 main.py
```

### Ejemplo de Uso
```
🔍==================================================
     ESCÁNER DE PUERTOS TCP - VERSIÓN BÁSICA
🔍==================================================

📍 Objetivo (IP o dominio): google.com
🔢 Puerto (1-65535): 80

🚀 Iniciando escaneo en google.com:80
------------------------------------------------------------
✅ [ABIERTO] Puerto 80 en google.com
------------------------------------------------------------
✅ RESULTADO: Puerto 80 está ABIERTO en google.com
🏁 Escaneo completado
```

## 🧪 Pruebas Recomendadas

### Puertos Comunes para Probar
- **google.com:80** (HTTP - usualmente abierto)
- **google.com:443** (HTTPS - usualmente abierto)
- **google.com:22** (SSH - usualmente cerrado)
- **127.0.0.1:80** (Local web - si tienes servidor local)

### Casos de Error para Probar
- **Dominio inexistente**: `sitiointerminante12345.com`
- **Puerto inválido**: `99999` (fuera de rango)
- **IP local**: `127.0.0.1` (varios puertos)

## 📈 Roadmap de Desarrollo

### ✅ Versión 1.0 - Básica (Actual)
- [x] Escaneo de puerto individual
- [x] Validación de entradas
- [x] Manejo de errores básico
- [x] Interfaz de usuario simple

### 🔄 Versión 2.0 - Múltiples Puertos
- [ ] Escaneo de rangos de puertos
- [ ] Escaneo de puertos comunes (top 1000)
- [ ] Bucles optimizados
- [ ] Contador de progreso

### 🚀 Versión 3.0 - Concurrencia
- [ ] Escaneo multihilo (threading)
- [ ] Escaneo paralelo masivo
- [ ] Configuración de hilos
- [ ] Optimización de velocidad

### 🎯 Versión 4.0 - Avanzada
- [ ] Detección de servicios (banner grabbing)
- [ ] Escaneo UDP
- [ ] Técnicas de escaneo sigiloso
- [ ] Exportación de resultados (JSON, CSV)

### 🌟 Versión 5.0 - Profesional
- [ ] Interfaz gráfica (GUI)
- [ ] Archivo de configuración
- [ ] Sistema de plugins
- [ ] Integración con otras herramientas

## 🧠 Conceptos Técnicos Profundos

### Socket Programming
```python
# Creación de socket TCP
sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
sock.settimeout(1.0)  # Timeout de 1 segundo
result = sock.connect_ex((target, port))  # Intento de conexión
```

### Manejo de Errores Específico
- **`socket.gaierror`**: Error de resolución DNS
- **`socket.timeout`**: Timeout de conexión
- **`ConnectionRefusedError`**: Conexión rechazada
- **`OSError`**: Error a nivel de sistema

### Validación de Datos
- **Rango de puertos**: 1-65535 (estándar TCP/IP)
- **Formato de IP**: Validación de direcciones válidas
- **Entrada de usuario**: Sanitización y verificación

## 🛡️ Consideraciones Éticas

⚠️ **Importante**: Este proyecto es puramente educativo.

- ✅ **Usar solo en redes propias o con permiso explícito**
- ✅ **Respetar la privacidad y seguridad de otros**
- ✅ **Aprender y experimentar responsablemente**
- ❌ **No usar para actividades maliciosas**
- ❌ **No escanear redes sin autorización**

## 📚 Recursos de Aprendizaje

### Documentación
- [Python Socket Documentation](https://docs.python.org/3/library/socket.html)
- [TCP/IP Fundamentals](https://tools.ietf.org/html/rfc1180)
- [Network Programming in Python](https://realpython.com/python-sockets/)

### Conceptos Relacionados
- **TCP Three-Way Handshake**: SYN, SYN-ACK, ACK
- **Port Numbers**: IANA assigned ports
- **Network Layers**: OSI Model implementation
- **Security**: Firewalls and port filtering

## 🤝 Contribuciones

Este es un proyecto educativo. Las contribuciones deben enfocarse en:
- Mejoras educativas
- Explicaciones más claras
- Nuevas características didácticas
- Documentación mejorada

## 📄 Licencia

Proyecto educativo de código abierto. Uso responsable permitido para aprendizaje.

---

**🎓 Creado con fines educativos para aprender sobre programación de redes y sistemas.**

*Última actualización: Noviembre 2025*