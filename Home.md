<html>

**Autor:** Esteban David Hernández Parra

**Asignatura:** Automatización y Control de Procesos

**Proyecto:** Gemelo digital de un tanque

**Periodo:** 2026-2


---
## Contenido

1. [[Descripción del proyecto](https://chatgpt.com/c/6ae8d4eb-a3fc-83e8-9ed9-8c26cdfd87cc#1-descripci%C3%B3n-del-proyecto)](#1-descripción-del-proyecto)
2. [[Objetivos y requisitos](https://chatgpt.com/c/6ae8d4eb-a3fc-83e8-9ed9-8c26cdfd87cc#2-objetivos-y-requisitos)](#2-objetivos-y-requisitos)
3. [[Restricciones de diseño](https://chatgpt.com/c/6ae8d4eb-a3fc-83e8-9ed9-8c26cdfd87cc#3-restricciones-de-dise%C3%B1o)](#3-restricciones-de-diseño)
4. [[Diseño de la solución](https://chatgpt.com/c/6ae8d4eb-a3fc-83e8-9ed9-8c26cdfd87cc#4-dise%C3%B1o-de-la-soluci%C3%B3n)](#4-diseño-de-la-solución)
5. [[Arquitectura del sistema](https://chatgpt.com/c/6ae8d4eb-a3fc-83e8-9ed9-8c26cdfd87cc#5-arquitectura-del-sistema)](#5-arquitectura-del-sistema)
6. [[Diseño del activo físico](https://chatgpt.com/c/6ae8d4eb-a3fc-83e8-9ed9-8c26cdfd87cc#6-dise%C3%B1o-del-activo-f%C3%ADsico)](#6-diseño-del-activo-físico)
7. [[Diseño del activo virtual: HMI en CODESYS](https://chatgpt.com/c/6ae8d4eb-a3fc-83e8-9ed9-8c26cdfd87cc#7-dise%C3%B1o-del-activo-virtual-hmi-en-codesys)](#7-diseño-del-activo-virtual-hmi-en-codesys)
8. [[Comunicación Modbus TCP](https://chatgpt.com/c/6ae8d4eb-a3fc-83e8-9ed9-8c26cdfd87cc#8-comunicaci%C3%B3n-modbus-tcp)](#8-comunicación-modbus-tcp)
9. [[Integración con Ubidots mediante MQTT](https://chatgpt.com/c/6ae8d4eb-a3fc-83e8-9ed9-8c26cdfd87cc#9-integraci%C3%B3n-con-ubidots-mediante-mqtt)](#9-integración-con-ubidots-mediante-mqtt)
10. [[Implementación del sistema](https://chatgpt.com/c/6ae8d4eb-a3fc-83e8-9ed9-8c26cdfd87cc#10-implementaci%C3%B3n-del-sistema)](#10-implementación-del-sistema)
11. [[Pruebas y validación](https://chatgpt.com/c/6ae8d4eb-a3fc-83e8-9ed9-8c26cdfd87cc#11-pruebas-y-validaci%C3%B3n)](#11-pruebas-y-validación)
12. [[Limitaciones y mejoras](https://chatgpt.com/c/6ae8d4eb-a3fc-83e8-9ed9-8c26cdfd87cc#12-limitaciones-y-mejoras)](#12-limitaciones-y-mejoras)
13. [[Uso de inteligencia artificial](https://chatgpt.com/c/6ae8d4eb-a3fc-83e8-9ed9-8c26cdfd87cc#13-uso-de-inteligencia-artificial)](#13-uso-de-inteligencia-artificial)
14. [[Conclusiones](https://chatgpt.com/c/6ae8d4eb-a3fc-83e8-9ed9-8c26cdfd87cc#14-conclusiones)](#14-conclusiones)

---

## 1. Descripción del proyecto

El proyecto consiste en el desarrollo de un gemelo digital de un tanque, integrando un activo físico, un activo virtual y una plataforma IoT para permitir el monitoreo y control de su estado.

La solución utiliza un **ESP32 DevKit V1** como dispositivo encargado de gestionar los estados del tanque y comunicar la información entre las diferentes plataformas.

El sistema se compone de tres elementos principales:

- **Activo físico:** ESP32 y circuitos de indicadores LED que representan los diferentes estados del tanque.
- **Activo virtual:** interfaz HMI desarrollada en CODESYS, donde se visualiza el nivel del tanque, sus estados y las condiciones de funcionamiento.
- **Plataforma IoT:** Ubidots, utilizada para visualizar remotamente el estado del tanque y enviar órdenes de control.

La comunicación entre el ESP32 y CODESYS se realiza mediante **Modbus TCP**, mientras que la conexión con Ubidots utiliza **MQTT** sobre Wi-Fi.

El sistema permite representar cuatro estados de nivel:

| Código | Estado del tanque | Porcentaje |
|:---:|---|---:|
| 0 | Vacío | 0 % |
| 1 | Nivel medio | 50 % |
| 2 | Lleno | 100 % |
| 3 | Sobrellenamiento | 125 % |

Además, cuenta con dos modos de operación:

- **Automático:** el nivel aumenta progresivamente en intervalos de tres segundos. Al alcanzar el 100 %, el sistema detiene el llenado y pasa a modo manual.
- **Manual:** permite seleccionar el nivel del tanque desde CODESYS, Ubidots o los comandos serie del ESP32.

También se contempla una condición de falla simulada y una función de reinicio general.

## 2. Objetivos y requisitos

El desarrollo se realizó teniendo en cuenta los requisitos establecidos para la actividad.

| N.º | Requisito | Solución implementada |
|:---:|---|---|
| 1 | Utilizar o modificar el activo físico de RA 2.3 | Integración del ESP32 con indicadores LED para representar los estados del tanque |
| 2 | Utilizar o modificar el activo virtual de RA 2.3 | HMI desarrollada en CODESYS |
| 3 | Conectar ambos activos mediante un microcontrolador y Modbus | ESP32 como servidor Modbus TCP y CODESYS como cliente |
| 4 | Publicar el estado del tanque en una plataforma IoT | Envío periódico de variables a Ubidots mediante MQTT |
| 5 | Modificar el estado del tanque desde una plataforma IoT | Recepción de órdenes desde Ubidots y actualización del estado del ESP32 |
| 6 | Sustentar la solución en cinco minutos | Demostración de la arquitectura, funcionamiento y pruebas |
| 7 | Elaborar una wiki técnica | Documentación de las fases de diseño, implementación y validación |

El objetivo principal es conseguir que el estado representado físicamente, el estado visualizado en CODESYS y la información publicada en Ubidots correspondan al mismo proceso.

## 3. Restricciones de diseño

Durante el desarrollo se tuvieron en cuenta las siguientes condiciones:

| Restricción | Consideración |
|---|---|
| Microcontrolador | ESP32 DevKit V1 |
| Comunicación con CODESYS | Modbus TCP mediante Wi-Fi |
| Comunicación IoT | MQTT |
| Plataforma IoT | Ubidots STEM |
| Representación física | Indicadores LED para representar los estados del tanque |
| Representación virtual | Nivel y sensores representados mediante variables y elementos gráficos en CODESYS |
| Conectividad | El ESP32 y el computador deben tener conectividad de red |
| Seguridad | El token de Ubidots y la contraseña Wi-Fi no deben publicarse en el código compartido |

Una consideración importante es que el sistema representa los niveles mediante estados programados. Por tanto, los indicadores LED no corresponden a sensores físicos de nivel instalados dentro de un tanque con líquido.

También se utiliza un nivel de 125 % para representar una condición de sobrellenamiento y comprobar la respuesta de las alarmas.

## 4. Diseño de la solución

### 4.1 Planteamiento del funcionamiento

Para diseñar la solución, primero definí cómo debía comportarse el tanque y qué elementos necesitaba para representar y controlar sus estados.

El sistema debía permitir modificar el nivel, seleccionar entre modo automático y manual, detectar condiciones de falla y mostrar la información tanto en el montaje físico como en la HMI.

A partir de estos requerimientos organicé el funcionamiento en bloques: entrada de órdenes, procesamiento de la lógica, actualización del estado y visualización de los resultados.

### 4.2 Diagrama de bloques de automatización

Para representar la solución utilicé un diagrama de bloques de automatización, tomando como referencia los diagramas clásicos de sistemas de control.

La intención fue identificar las señales de entrada, el controlador, el proceso, las salidas y la realimentación de información.

En este proyecto, las órdenes de nivel y el modo de funcionamiento constituyen las entradas del sistema. El ESP32 procesa estas órdenes y actualiza el estado lógico del tanque. Posteriormente, ese estado se refleja en los indicadores físicos, la HMI de CODESYS y el Dashboard de Ubidots.

El diagrama representa el flujo de las señales y la relación entre los diferentes elementos:

```mermaid
flowchart LR
    A["Entradas de referencia<br/>Nivel y modo"] --> B["Controlador<br/>ESP32"]
    B --> C["Lógica del proceso<br/>Automático y manual"]
    C --> D["Estado del tanque<br/>0 %, 50 %, 100 %, 125 %"]
    D --> E["Salidas físicas<br/>LEDs"]
    D --> F["Visualización HMI<br/>CODESYS"]
    D --> G["Plataforma IoT<br/>Ubidots"]
    F -.-> H["Monitoreo del estado"]
    G -.-> H
    H -.-> A
```

El diagrama permite identificar las principales señales del sistema:

| Elemento | Función |
|---|---|
| Entradas de referencia | Definen el nivel solicitado y el modo de operación |
| Controlador ESP32 | Procesa las órdenes y administra el estado |
| Lógica del proceso | Determina el comportamiento automático o manual |
| Estado del tanque | Representa el nivel actual y las condiciones del proceso |
| Salidas físicas | Actualizan los indicadores LED |
| CODESYS | Visualiza el estado del tanque mediante la HMI y permite enviar órdenes |
| Ubidots | Permite publicar información y enviar órdenes remotas |

En esta implementación la realimentación corresponde a la información del estado del tanque que se transmite a CODESYS y Ubidots. No se utiliza un comparador de error ni un controlador PID, ya que el sistema trabaja con estados discretos y lógica programada.

### 4.3 Lógica de funcionamiento

El proceso comienza con el tanque en modo manual y nivel 0 %.

Cuando se selecciona el modo automático, el ESP32 reinicia el nivel y comienza a incrementarlo progresivamente:

1. Después de tres segundos, alcanza el 50 %.
2. Después de otros tres segundos, alcanza el 100 %.
3. Al llegar al 100 %, detiene el llenado automático y cambia a modo manual.

En modo manual, el operador puede seleccionar los niveles disponibles. Si se solicita el nivel 125 %, el sistema activa la condición de sobrellenamiento y los indicadores correspondientes.

El sistema también permite simular una falla y ejecutar un reinicio general.

### 4.4 Estados del tanque

| Nivel | Representación | Indicadores físicos |
|---:|---|---|
| 0 | Tanque vacío | LED de vacío |
| 1 | Nivel 50 % | LED de 50 % |
| 2 | Nivel 100 % | LED de 100 % |
| 3 | Sobrellenamiento | LEDs de vacío, 50 %, 100 % y error |

### 4.5 Modos de operación

| Modo | Código | Funcionamiento |
|---|:---:|---|
| Automático | 0 | Incrementa el nivel cada tres segundos hasta llegar al 100 % |
| Manual | 1 | Permite seleccionar el nivel solicitado |

El cambio de automático a manual al alcanzar el 100 % evita que el proceso continúe incrementando el nivel de manera automática.

## 5. Arquitectura del sistema

La arquitectura está organizada alrededor del ESP32, que funciona como elemento de comunicación entre el activo físico, la HMI y la plataforma IoT.

### 5.1 Diagrama de arquitectura

```mermaid
flowchart TB
    subgraph FISICO["Activo físico"]
        LED["Indicadores LED"]
        ESP["ESP32 DevKit V1"]
        ESP --> LED
    end

    subgraph VIRTUAL["Activo virtual"]
        CODESYS["CODESYS Control Win V3"]
        HMI["HMI del tanque"]
        CODESYS <--> HMI
    end

    subgraph IOT["Plataforma IoT"]
        UBIDOTS["Ubidots STEM"]
        DASH["Dashboard Datos Tanque"]
        UBIDOTS <--> DASH
    end

    ESP <-->|"Modbus TCP<br/>Puerto 502"| CODESYS
    ESP <-->|"MQTT<br/>Puerto 1883"| UBIDOTS
```

### 5.2 Elementos utilizados

| Elemento | Función |
|---|---|
| ESP32 DevKit V1 | Procesamiento de estados y comunicación |
| CODESYS V3.5.22 | Desarrollo y ejecución de la aplicación de control |
| CODESYS Control Win V3 x64 | Ejecución del controlador en el computador |
| ModbusFB 4.5.0.0 | Funciones de comunicación Modbus en CODESYS |
| Modbus TCP | Intercambio de registros entre CODESYS y ESP32 |
| Wi-Fi | Conectividad entre los dispositivos |
| PubSubClient | Comunicación MQTT desde Arduino |
| MQTT | Publicación y recepción de información IoT |
| Ubidots STEM | Monitoreo y control remoto |
| LEDs | Representación física de los estados del tanque |

### 5.3 Direccionamiento de red

Durante las pruebas se utilizaron los siguientes parámetros:

| Dispositivo | Dirección IP |
|---|---|
| ESP32 | `10.113.97.245` |
| Computador con CODESYS | `10.113.97.200` |
| Puerto Modbus TCP | `502` |
| Puerto MQTT | `1883` |

El ESP32 se conecta a la red Wi-Fi y utiliza la misma interfaz de red para atender las solicitudes Modbus TCP y establecer la conexión MQTT con Ubidots.

## 6. Diseño del activo físico

### 6.1 Microcontrolador ESP32

El ESP32 DevKit V1 es el elemento principal del activo físico. Se encarga de ejecutar la lógica de funcionamiento del tanque, controlar los indicadores LED y gestionar las comunicaciones.

El microcontrolador mantiene dos conexiones de comunicación:

- Servidor Modbus TCP para intercambiar información con CODESYS.
- Cliente MQTT para enviar y recibir información desde Ubidots.

### 6.2 Asignación de pines

La distribución utilizada para los indicadores físicos es:

| GPIO | Elemento | Función |
|---|---|---|
| GPIO 18 | LED vacío | Indica el nivel 0 % |
| GPIO 19 | LED 50 % | Indica el nivel 50 % |
| GPIO 21 | LED 100 % | Indica el nivel 100 % |
| GPIO 22 | LED de error | Indica falla o sobrellenamiento |

Los indicadores se actualizan mediante la función `actualizarLEDs()`, que determina qué salidas deben activarse según el estado actual del tanque.

### 6.3 Lógica de los indicadores

La lógica de activación se organiza de la siguiente manera:

```text
Nivel del tanque
    |
    |---- 0  --> LED GPIO18
    |
    |---- 1  --> LED GPIO19
    |
    |---- 2  --> LED GPIO21
    |
    |---- 3  --> LED GPIO18 + GPIO19
                 + GPIO21 + GPIO22

Falla simulada --> LED GPIO22
```

Cuando se presenta un sobrellenamiento, los tres indicadores de nivel se encienden junto con el indicador de error. Esto permite distinguir visualmente esta condición.

### 6.4 Representación física

El activo físico utiliza los indicadores LED como representación de los estados lógicos del tanque. Estos permiten comprobar que las órdenes recibidas por el ESP32 se traducen en cambios de las salidas digitales.

## 7. Diseño del activo virtual: HMI en CODESYS

### 7.1 Desarrollo de la interfaz

El activo virtual fue desarrollado en CODESYS mediante una HMI que representa el tanque y permite visualizar sus diferentes estados.

La interfaz utiliza variables vinculadas al programa `MODBUS_PRG`, encargado de establecer la comunicación con el ESP32.

La HMI representa:

- Nivel actual del tanque.
- Capas visuales correspondientes a los niveles.
- Sensores virtuales de nivel.
- Indicadores de estado.
- Condición de falla y sobrellenamiento.
- Controles de operación y reinicio.

### 7.2 Representación de los niveles

Las capas visuales del tanque se actualizan de acuerdo con el nivel recibido:

| Nivel | Porcentaje | Representación en HMI |
|---:|---:|---|
| 0 | 0 % | Tanque vacío |
| 1 | 50 % | Capa inferior visible |
| 2 | 100 % | Capas inferior y central visibles |
| 3 | 125 % | Capas inferior, central y superior visibles |

La HMI también utiliza sensores virtuales que se activan según el estado del tanque:

| Variable lógica | Condición |
|---|---|
| `xSensorBajo` | Nivel mayor o igual a 1 |
| `xSensorMedio` | Nivel mayor o igual a 2 |
| `xSensorAlto` | Nivel mayor o igual a 3 |
| `xSensorSobrellenamiento` | Nivel mayor o igual a 3 |

Estos sensores son señales derivadas de la variable de nivel; no representan mediciones provenientes de sensores físicos instalados en el tanque.

### 7.3 Variables principales de CODESYS

El programa `MODBUS_PRG` utiliza variables para gestionar la conexión, las solicitudes de lectura y escritura y la representación del estado del tanque.

| Variable | Tipo | Función |
|---|---|---|
| `fbCliente` | `ModbusFB.ClientTCP` | Gestiona la conexión TCP |
| `fbLeerHR0` | `ModbusFB.ClientRequestReadHoldingRegisters` | Lee los registros del ESP32 |
| `fbEscribirModo` | `ModbusFB.ClientRequestWriteSingleRegister` | Escribe el modo de operación |
| `fbEscribirNivel` | `ModbusFB.ClientRequestWriteSingleRegister` | Escribe el nivel solicitado |
| `fbEscribirFalla` | `ModbusFB.ClientRequestWriteSingleRegister` | Escribe el estado de falla |
| `fbEscribirReinicio` | `ModbusFB.ClientRequestWriteSingleRegister` | Envía la orden de reinicio |
| `aIP` | `ARRAY[0..3] OF BYTE` | Dirección IP del ESP32 |
| `aDatosHR` | `ARRAY[0..3] OF UINT` | Almacena los registros leídos |
| `xConexionOK` | `BOOL` | Indica conexión establecida |
| `xErrorModbus` | `BOOL` | Indica error de comunicación |
| `xLecturaOK` | `BOOL` | Indica lectura correcta |
| `uiNivelActual` | `UINT` | Nivel actual recibido |
| `uiNivelPorcentaje` | `UINT` | Porcentaje representado |
| `xFallaActual` | `BOOL` | Estado de falla recibido |
| `xEnviarModo` | `BOOL` | Solicita escritura del modo |
| `xEnviarNivel` | `BOOL` | Solicita escritura del nivel |
| `xEnviarFalla` | `BOOL` | Solicita escritura de la falla |
| `xEnviarReinicio` | `BOOL` | Solicita reinicio |

También se utilizan variables para controlar las capas visuales, los sensores virtuales y los indicadores de la HMI.

### 7.4 Lectura y actualización de la HMI

CODESYS realiza lecturas periódicas de los registros del ESP32. El programa utiliza una máquina de estados para organizar las operaciones de lectura y escritura.

La lectura de los cuatro primeros registros se realiza cada 500 milisegundos.

Después de una lectura correcta, los datos se asignan a las variables de la aplicación y se actualizan los elementos gráficos.

El porcentaje se calcula de la siguiente forma:

```iecst
IF uiNivelActual = 3 THEN
    uiNivelPorcentaje := 125;
ELSE
    uiNivelPorcentaje := uiNivelActual * 50;
END_IF;
```

La condición de error de la HMI combina el error de comunicación, la falla simulada y el sobrellenamiento:

```iecst
xLedError := xErrorModbus
             OR xFallaActual
             OR xLedSobrellenado;
```

Esto permite que el indicador de error represente tanto problemas de comunicación como condiciones anormales del proceso.

## 8. Comunicación Modbus TCP

### 8.1 Configuración

La comunicación entre CODESYS y el ESP32 se implementó mediante Modbus TCP.

El ESP32 funciona como **servidor Modbus TCP**, mientras que CODESYS actúa como **cliente Modbus TCP**.

La conexión utiliza el puerto `502` y permite leer y escribir registros de tipo Holding Register.

### 8.2 Mapa de registros

Se definió el siguiente mapa de registros:

| Registro | Nombre | Función | Valores |
|---|---|---|---|
| HR0 | Nivel actual | Estado actual del tanque | 0 a 3 |
| HR1 | Modo | Modo de operación | 0 automático / 1 manual |
| HR2 | Consigna | Nivel solicitado | 0 a 3 |
| HR3 | Falla | Estado de falla simulada | 0 normal / 1 falla |
| HR4 | Reinicio | Solicitud de reinicio | 0 normal / 1 reiniciar |

### 8.3 Funcionamiento de la comunicación

El proceso de comunicación se desarrolla de la siguiente manera:

1. CODESYS establece una conexión TCP con la dirección IP del ESP32.
2. El ESP32 mantiene activos los registros Holding Register.
3. CODESYS solicita la lectura de HR0 a HR3.
4. El ESP32 responde con los valores actuales.
5. CODESYS procesa los datos y actualiza la HMI.
6. Cuando el operador modifica el estado desde CODESYS, el programa escribe el registro correspondiente.
7. El ESP32 recibe la escritura, procesa la orden y actualiza el estado del tanque.

### 8.4 Diagrama de secuencia

```mermaid
sequenceDiagram
    participant HMI as HMI CODESYS
    participant PLC as MODBUS_PRG
    participant ESP as ESP32
    participant LED as LEDs

    HMI->>PLC: Solicitar cambio de nivel
    PLC->>ESP: Escribir HR2
    ESP->>ESP: Procesar consigna
    ESP->>LED: Actualizar indicadores
    ESP-->>PLC: Actualizar HR0
    PLC->>ESP: Leer HR0-HR3
    ESP-->>PLC: Responder registros
    PLC->>HMI: Actualizar nivel y alarmas
```

### 8.5 Validación de la conexión

Durante las pruebas se verificó que:

- El puerto TCP 502 del ESP32 era accesible desde el computador.
- CODESYS establecía la conexión correctamente.
- `xConexionOK` permanecía en TRUE.
- `xLecturaOK` permanecía en TRUE.
- `xErrorModbus` permanecía en FALSE.
- Una escritura manual sobre el registro de consigna permitía modificar el estado del ESP32.

También se comprobó la activación de los indicadores físicos mediante órdenes enviadas desde CODESYS.

## 9. Integración con Ubidots mediante MQTT

### 9.1 Plataforma IoT

Para cumplir con el requisito de monitoreo y control remoto se utilizó **Ubidots STEM**.

La plataforma permite visualizar las variables publicadas por el ESP32 y enviar órdenes mediante widgets de control.

La conexión se realiza utilizando MQTT, un protocolo de mensajería que permite intercambiar información entre dispositivos y plataformas IoT.

### 9.2 Configuración MQTT

La conexión del ESP32 con Ubidots utiliza los siguientes parámetros:

| Parámetro | Configuración |
|---|---|
| Servidor MQTT | `industrial.api.ubidots.com` |
| Puerto | `1883` |
| Usuario | Token de Ubidots |
| Contraseña | Vacía |
| Dispositivo | `tanque-digital` |
| Biblioteca Arduino | `PubSubClient` |

El token se almacena en el código del ESP32 como credencial privada y no se incluye en la documentación pública.

### 9.3 Variables creadas en Ubidots

Se crearon las siguientes variables:

| Variable | Descripción | Valores |
|---|---|---|
| `nivel_actual` | Nivel actual del tanque | 0, 50, 100, 125 |
| `modo` | Modo de operación | 0 automático / 1 manual |
| `falla` | Estado de falla | 0 normal / 1 falla |
| `orden_nivel` | Orden remota de nivel | 0, 1, 2, 3 |
| `reiniciar` | Solicitud de reinicio general | 0 normal / 1 reiniciar |

Las variables se configuraron como Raw para almacenar los valores numéricos enviados por el ESP32.

### 9.4 Publicación de información

El ESP32 publica periódicamente el estado del tanque en Ubidots, utilizando un intervalo de cinco segundos.

El tema MQTT utilizado es:

```text
/v1.6/devices/tanque-digital
```

El mensaje publicado tiene la siguiente estructura:

```json
{
  "nivel_actual": 50,
  "modo": 1,
  "falla": 0
}
```

Los valores corresponden al nivel porcentual, el modo de operación y el estado de falla.

La función `publicarEstadoUbidots()` construye el mensaje y lo envía al servidor MQTT.

### 9.5 Recepción de órdenes

Para permitir el control remoto, el ESP32 se suscribe al siguiente tema:

```text
/v1.6/devices/tanque-digital/orden_nivel/lv
```

Cuando recibe un valor entre 0 y 3, lo interpreta como una orden de nivel.

| Valor recibido | Acción |
|---:|---|
| 0 | Solicitar tanque vacío |
| 1 | Solicitar nivel 50 % |
| 2 | Solicitar nivel 100 % |
| 3 | Solicitar sobrellenamiento |

El ESP32 procesa la orden y actualiza los registros correspondientes:

- HR1: modo manual.
- HR2: nivel solicitado.

Posteriormente, el ESP32 actualiza HR0 y CODESYS recibe el nuevo estado mediante Modbus TCP.

### 9.6 Dashboard de Ubidots

Se creó un Dashboard llamado **Datos Tanque**, destinado a visualizar y controlar el sistema.

El panel incorpora los siguientes widgets:

| Widget | Variable | Función |
|---|---|---|
| Indicador | `nivel_actual` | Visualizar el porcentaje del tanque |
| Indicador de estado | `modo` | Mostrar automático o manual |
| Indicador | `falla` | Mostrar el estado de falla |
| Control deslizante | `orden_nivel` | Enviar órdenes de nivel |
| Interruptor | `reiniciar` | Enviar la orden de reinicio |

El control deslizante de `orden_nivel` utiliza un rango de 0 a 3, con incrementos de una unidad.

La variable `modo` se publica desde el ESP32 para mostrar el estado de funcionamiento. Para permitir modificar el modo directamente desde Ubidots también sería necesario incorporar la recepción de esa variable en el código MQTT.

El interruptor de `reiniciar` utiliza los valores 0 y 1.

### 9.7 Reinicio remoto

Se definió una variable denominada `reiniciar`, destinada a permitir el reinicio del tanque desde Ubidots.

El tema MQTT previsto para recibir esta orden es:

```text
/v1.6/devices/tanque-digital/reiniciar/lv
```

Cuando el ESP32 recibe el valor 1, debe ejecutar la función:

```cpp
reiniciarSistema(false);
```

Esta función realiza las siguientes acciones:

- Establece el nivel en 0 %.
- Desactiva la falla simulada.
- Desactiva la condición de sobrellenamiento.
- Cambia el modo de operación a manual.
- Actualiza los registros Modbus.
- Actualiza los LEDs.

Después del procesamiento, la variable `reiniciar` debe volver a 0 para quedar preparada para una nueva solicitud.

La recepción de esta orden debe estar habilitada mediante la suscripción MQTT correspondiente y su ejecución debe comprobarse mediante una prueba específica.

## 10. Implementación del sistema

### 10.1 Implementación del programa del ESP32

El programa del ESP32 se desarrolló en Arduino IDE.

Las bibliotecas principales utilizadas son:

```cpp
#include <WiFi.h>
#include <ModbusIP_ESP8266.h>
#include <PubSubClient.h>
```

Cada biblioteca cumple una función específica:

| Biblioteca | Función |
|---|---|
| `WiFi.h` | Conexión del ESP32 a la red inalámbrica |
| `ModbusIP_ESP8266.h` | Implementación del servidor Modbus TCP |
| `PubSubClient.h` | Comunicación MQTT con Ubidots |

El programa se organiza en diferentes funciones para separar la conexión, la comunicación, la lógica del tanque y la actualización de indicadores.

| Función | Responsabilidad |
|---|---|
| `setup()` | Configuración inicial del ESP32 |
| `conectarWiFi()` | Conexión a la red inalámbrica |
| `loop()` | Ejecución continua de las tareas |
| `gestionarMQTT()` | Conexión y reconexión con Ubidots |
| `recibirOrdenUbidots()` | Procesamiento de órdenes remotas |
| `publicarEstadoUbidots()` | Publicación del estado del tanque |
| `procesarModbus()` | Lectura y procesamiento de registros |
| `actualizarLEDs()` | Actualización de indicadores físicos |
| `reiniciarSistema()` | Reinicio general |
| `procesarComando()` | Procesamiento de comandos por Monitor Serie |
| `mostrarEstado()` | Visualización del estado en el Monitor Serie |

### 10.2 Implementación de CODESYS

En CODESYS se creó el programa `MODBUS_PRG`, que se ejecuta junto con el programa principal en la tarea `MainTask`.

La tarea está configurada con un intervalo de 20 milisegundos.

La comunicación utiliza la biblioteca `ModbusFB` y una máquina de estados para organizar las solicitudes de lectura y escritura.

Las operaciones principales son:

- Establecimiento de conexión.
- Lectura de los registros del ESP32.
- Escritura del modo de operación.
- Escritura del nivel solicitado.
- Escritura del estado de falla.
- Escritura de la orden de reinicio.

### 10.3 Implementación de Ubidots

La implementación en Ubidots se realizó en tres etapas:

1. Creación del dispositivo `tanque-digital`.
2. Creación de las variables para monitoreo y control.
3. Configuración del Dashboard `Datos Tanque`.

El ESP32 publica las variables de estado y recibe las órdenes mediante los temas MQTT configurados.

### 10.4 Flujo completo de funcionamiento

```mermaid
flowchart LR
    A["Dashboard Ubidots"] -->|"MQTT: orden"| B["ESP32"]
    B -->|"Modbus TCP: HR0-HR3"| C["CODESYS"]
    C --> D["HMI"]
    B --> E["LEDs físicos"]
    B -->|"MQTT: estado"| A
```

Esta arquitectura permite que las tres representaciones del tanque compartan la información generada por el ESP32.

## 11. Pruebas y validación

La validación se organizó en pruebas individuales de comunicación y pruebas de funcionamiento integrado.

### 11.1 Pruebas de conectividad

| Prueba | Procedimiento | Resultado |
|---|---|---|
| Conexión Wi-Fi | Conectar el ESP32 a la red inalámbrica | Verificada |
| Dirección IP | Consultar la dirección asignada al ESP32 | Verificada |
| Puerto Modbus | Ejecutar `Test-NetConnection` hacia el puerto 502 | Verificada |
| Conexión CODESYS | Comprobar el estado de conexión del cliente Modbus | Verificada |
| Lectura de registros | Consultar HR0 a HR3 desde CODESYS | Verificada |
| Escritura Modbus | Enviar una consigna desde CODESYS | Verificada |
| Conexión MQTT | Comprobar la conexión con Ubidots | Verificada mediante publicación de datos |

### 11.2 Pruebas del activo físico

Se realizaron pruebas de los indicadores LED mediante órdenes procesadas por el ESP32.

| Estado | Orden | Resultado esperado |
|---|---:|---|
| Vacío | 0 | LED GPIO18 encendido |
| 50 % | 1 | LED GPIO19 encendido |
| 100 % | 2 | LED GPIO21 encendido |
| Sobrellenamiento | 3 | LEDs GPIO18, GPIO19, GPIO21 y GPIO22 encendidos |
| Falla | Activación de falla | LED GPIO22 encendido |

### 11.3 Pruebas de CODESYS

Se verificaron los estados de las variables de comunicación:

| Variable | Resultado observado |
|---|---|
| `xConexionOK` | TRUE |
| `xLecturaOK` | TRUE |
| `xErrorModbus` | FALSE |

También se comprobó que una escritura manual sobre la consigna permitía activar el indicador correspondiente en el ESP32.

### 11.4 Pruebas de Ubidots

Se verificó que el ESP32 publicara periódicamente el estado del tanque.

Un ejemplo del mensaje observado en el Monitor Serie fue:

```text
Estado publicado:
{"nivel_actual":0,"modo":1,"falla":0}
```

El mensaje confirma la transmisión de las tres variables hacia Ubidots.

También se probó el control remoto del nivel desde el Dashboard. Al seleccionar una orden, el ESP32 recibió el valor, lo procesó y actualizó el estado del tanque. Se comprobó el funcionamiento de esta comunicación y su integración con CODESYS.

### 11.5 Matriz general de validación

| N.º | Prueba | Estado |
|---:|---|---|
| 1 | Conexión Wi-Fi del ESP32 | Verificada |
| 2 | Inicio del servidor Modbus TCP | Verificada |
| 3 | Conexión entre CODESYS y ESP32 | Verificada |
| 4 | Lectura de registros Modbus | Verificada |
| 5 | Escritura de consignas desde CODESYS | Verificada |
| 6 | Actualización de indicadores LED | Verificada |
| 7 | Publicación de variables en Ubidots | Verificada |
| 8 | Recepción de órdenes desde Ubidots | Verificada |
| 9 | Actualización del estado en CODESYS después de una orden IoT | Verificada |
| 10 | Reinicio remoto desde Ubidots | Pendiente de verificación final |

### 11.6 Resultados de validación

Las pruebas permitieron comprobar la comunicación entre los componentes principales del sistema.

En primer lugar, se verificó que el ESP32 pudiera conectarse a la red Wi-Fi y establecer el servidor Modbus TCP. Posteriormente, CODESYS logró establecer la conexión y leer los registros correspondientes al estado del tanque.

También se comprobó que las órdenes enviadas desde CODESYS se procesaran en el ESP32 y generaran cambios en los indicadores físicos.

En la integración IoT se verificó que los valores de nivel, modo y falla fueran publicados en Ubidots. Además, se comprobó que las órdenes de nivel enviadas desde el Dashboard fueran recibidas por el ESP32 y se reflejaran en el estado del tanque y en CODESYS.

La función de reinicio remoto se definió mediante una variable adicional de Ubidots. Su resultado debe registrarse después de realizar la prueba específica de recepción y ejecución de la orden.

## 12. Limitaciones y mejoras

### 12.1 Limitaciones

Durante el desarrollo se identificaron las siguientes consideraciones:

- El nivel del tanque se representa mediante estados discretos y no mediante una medición continua de un sensor físico.
- Los sensores mostrados en CODESYS son señales virtuales calculadas a partir del nivel recibido.
- La comunicación IoT depende de la disponibilidad de la conexión Wi-Fi y del servicio de Ubidots.
- El protocolo MQTT utilizado permite enviar y recibir información, pero la comunicación se realiza mediante el puerto 1883 sin cifrado TLS.
- El reinicio remoto requiere comprobar que el widget envíe el valor correcto y que el estado vuelva a cero después de ejecutarse.

### 12.2 Mejoras futuras

Como posibles mejoras del sistema se plantean:

- Incorporar sensores físicos de nivel para sustituir los estados simulados.
- Incorporar medición continua del nivel mediante un sensor adecuado.
- Implementar comunicación MQTT cifrada mediante TLS.
- Añadir un registro histórico de cambios de nivel y fallas.
- Incorporar notificaciones ante condiciones de sobrellenamiento.
- Mejorar el Dashboard con indicadores de estado y tendencias históricas.
- Incorporar confirmación de recepción de órdenes remotas para mejorar la trazabilidad del control.

## 13. Uso de inteligencia artificial

Durante el desarrollo utilicé ChatGPT como herramienta de apoyo para la investigación, comprensión de conceptos técnicos, solución de problemas puntuales y organización de la documentación.

La inteligencia artificial no reemplazó el desarrollo ni las pruebas del sistema. La utilicé para orientarme en la implementación de diferentes componentes y facilitar la comprensión de los protocolos y herramientas empleados.

### 13.1 Consultas técnicas

Algunas de las consultas realizadas estuvieron relacionadas con:

- Cómo establecer la comunicación entre CODESYS y un ESP32 mediante Modbus TCP.
- Cómo configurar el ESP32 como servidor Modbus TCP.
- Cómo organizar los registros Holding Register para representar el nivel, el modo y las fallas del tanque.
- Cómo implementar una máquina de estados en CODESYS para leer y escribir registros Modbus.
- Cómo integrar Ubidots con un ESP32 mediante MQTT.
- Cómo publicar variables del tanque en Ubidots utilizando la biblioteca PubSubClient.
- Cómo recibir órdenes desde Ubidots y trasladarlas a los registros Modbus.
- Cómo implementar un reinicio remoto del tanque.
- Cómo organizar las pruebas de comunicación entre el activo físico, la HMI y la plataforma IoT.

### 13.2 Apoyo en el diagrama de bloques

También utilicé inteligencia artificial para desarrollar el diagrama de bloques de automatización presentado en el apartado de diseño de la solución.

Inicialmente tenía claro el funcionamiento general del tanque, pero necesitaba organizar las entradas, el procesamiento, las salidas y las señales de realimentación en una representación técnica.

Con ayuda de ChatGPT pude identificar los bloques principales, organizar la secuencia de funcionamiento y representar la relación entre las órdenes de nivel, la lógica del ESP32 y la visualización en CODESYS y Ubidots.

Después revisé el diagrama y ajusté sus elementos para que correspondieran con la arquitectura que realmente implementé. De esta manera, la IA me sirvió como apoyo para estructurar y comprender la representación, mientras que la lógica y el funcionamiento se contrastaron con el desarrollo realizado.

### 13.3 Uso de IA para la documentación

También utilicé ChatGPT para organizar la información técnica en una estructura compatible con GitHub Wiki.

El apoyo se concentró en:

- Organización de las secciones de diseño, implementación y validación.
- Elaboración de tablas de variables y registros.
- Organización de diagramas de arquitectura y secuencia.
- Explicación de los protocolos de comunicación.
- Organización de los resultados y las limitaciones.

### 13.4 Verificación de las respuestas

Las respuestas proporcionadas por la IA se contrastaron con el funcionamiento observado durante el desarrollo.

La validación se realizó mediante:

- Compilación y ejecución del código en Arduino IDE.
- Comprobación de la conexión Wi-Fi.
- Pruebas de comunicación Modbus TCP.
- Verificación de las variables de estado en CODESYS.
- Observación de los indicadores LED.
- Comprobación de los mensajes publicados en Ubidots.
- Pruebas de envío de órdenes desde el Dashboard.

De esta manera, las recomendaciones técnicas se utilizaron como apoyo y se conservaron aquellas que pudieron comprobarse en el sistema.

## 14. Conclusiones

El desarrollo permitió integrar un activo físico, una interfaz virtual y una plataforma IoT para construir un gemelo digital de un tanque.

La utilización del ESP32 como elemento central permitió establecer dos canales de comunicación independientes: Modbus TCP para intercambiar información con CODESYS y MQTT para conectarse con Ubidots.

La comunicación Modbus TCP permitió actualizar los registros del tanque y mantener sincronizada la información entre el microcontrolador y la HMI. Por su parte, MQTT permitió publicar el estado del tanque y recibir órdenes desde una plataforma remota.

La integración con Ubidots amplió las capacidades del sistema al permitir el monitoreo y control desde un Dashboard accesible por internet.

Las pruebas realizadas permitieron verificar la conexión Wi-Fi, el servidor Modbus TCP, la comunicación con CODESYS, la publicación de datos en Ubidots y la recepción de órdenes de nivel desde la plataforma IoT.

Como resultado, se obtuvo una solución integrada en la que el estado del tanque puede ser representado mediante indicadores físicos, visualizado en CODESYS y monitoreado y controlado desde Ubidots.

El proyecto también permitió aplicar conceptos de automatización, comunicación industrial e Internet de las Cosas, mostrando cómo diferentes plataformas pueden trabajar conjuntamente para representar y controlar un mismo proceso.