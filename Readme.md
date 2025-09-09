# Proyecto de Optimización Distribuida y Centralizada con Blockchain y MQTT

Este proyecto implementa dos enfoques para procesos de optimización energética utilizando **agentes distribuidos**, **comunicación vía MQTT** y **registro de transacciones en Blockchain**.  

La estructura principal del repositorio está organizada en dos carpetas:  

- 📂 `Casos_RD/` → Implementación de escenarios distribuidos mediante **Replicator Dynamics (RD)**.  
- 📂 `opti_centralizada/` → Implementación de la **optimización centralizada**.  

---

## 📂 Estructura del Proyecto

### 1. Carpeta `Casos_RD/`

Contiene cuatro escenarios de simulación (`caso1/`, `caso2/`, `caso3/`, `caso4/`).  
Cada caso incluye **6 agentes** (`agente1/` … `agente6/`), y dentro de cada agente se encuentran los siguientes archivos:

- **`agente.py`** → Código principal del agente.  
  - Suscripción y publicación en **MQTT**.  
  - Interacción con **Blockchain**.  

- **`config.json`** → Archivo de configuración.  
  - Parámetros de los *topics* MQTT.  
  - Configuración de los parámetros de optimización.  

- **`evolution_data.csv`** → Registro de la evolución de los valores de potencia durante el proceso de optimización.  

- **`register_transactions.txt`** → Transacciones realizadas y almacenadas en Blockchain.  

- **`state_optimization.json`** → Información recibida por el administrador mediante MQTT.  

> En conjunto, cada carpeta de agente representa la ejecución independiente de un participante dentro del escenario de optimización distribuida.

---

### 2. Carpeta `opti_centralizada/`

Contiene la implementación del esquema de **optimización centralizada**, con los siguientes elementos:

- **`integration.py`**  
  - Código correspondiente al administrador.  
  - Ejecuta el proceso de optimización centralizada.  
  - Envía los resultados a cada agente a través de **MQTT**.  

- **`make_transaction.py`**  
  - Código de ejecución para cada agente en este enfoque.  
  - Suscripción y publicación en **MQTT**.  
  - Ejecución de transacciones en Blockchain con los resultados recibidos.  

- **`config.json`**  
  - Configuración de parámetros de *topics* MQTT para que cada agente reciba su resultado de optimización.  

- 📂 **`RegisterTransactions/`**  
  - Contiene la implementación con **6 agentes**, registrando las transacciones correspondientes en Blockchain.  

---

## 🚀 Ejecución

### Casos distribuidos (`Casos_RD/`)
1. Seleccionar un caso (`caso1/` … `caso4/`).  
2. Configurar los parámetros en `config.json` de cada agente.  
3. Ejecutar `agente.py` en cada carpeta de agente para iniciar la simulación.  

### Optimización centralizada (`opti_centralizada/`)
1. Configurar parámetros en `config.json`.  
2. Ejecutar `integration.py` para resolver la optimización y enviar resultados vía MQTT.  
3. Ejecutar `make_transaction.py` en cada agente para recibir la información y registrar la transacción en Blockchain.  

---

## 📌 Notas

- Los archivos `.csv` y `.txt` son salidas de cada ejecución y permiten analizar el desempeño y las transacciones de los agentes.  
- Se recomienda ejecutar primero el administrador (`integration.py`) en el caso centralizado, antes de lanzar los agentes.  
- En los casos distribuidos (`Casos_RD/`), todos los agentes funcionan de manera autónoma y coordinada vía RD.  
