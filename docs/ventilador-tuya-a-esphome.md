---
title: "Liberando un ventilador Tuya: de la nube a ESPHome"
fecha: 2026-08-20
tags:
  - esphome
  - home-assistant
  - tuya
  - tuyamcu
  - domotica
  - esp8266
estado: terminado
---

# Liberando un ventilador Tuya: de la nube a ESPHome

Tenía un ventilador de torre que funcionaba con la app de Tuya. Funcionaba bien, sí, pero con una condición incómoda: **cada vez que quería subirle la velocidad, la orden viajaba hasta un servidor en China y volvía**. Si se caía internet, el ventilador quedaba reducido a sus botones físicos. Y toda la lógica de mi casa vive en Home Assistant, en local.

Este es el registro de cómo lo convertí en un dispositivo ESPHome que responde en milisegundos y sin salir de mi red. Incluyo los tropiezos, porque fueron la mitad del trabajo.

---

## Lo que hay dentro: dos cerebros, no uno

El primer hallazgo importante llega al abrir el aparato y mirar la placa.

![Placa del ventilador con el módulo WBR3 y el MCU CMS79F726](img/placa-ventilador-wbr3.jpeg)

Ahí se ven los dos protagonistas:

- **WBR3** (marcado `U2`, el módulo blanco con la antena serigrafiada): es **solo la radio**. WiFi y Bluetooth. No controla absolutamente nada del ventilador.
- **CMS79F726** (el integrado negro de 24 patas, abajo): este es el **cerebro real**. Maneja las velocidades, la oscilación, el temporizador y los LED del panel.

Y aquí está la clave de todo el proyecto: **esos dos chips se hablan por un cable serie (UART) usando un protocolo llamado TuyaMCU**.

Es la arquitectura de la inmensa mayoría de los electrodomésticos Tuya. El módulo WiFi es "tonto": recibe órdenes de la nube y las traduce a mensajes serie para el MCU, que es quien realmente ejecuta. El MCU no sabe nada de WiFi ni de internet.

Eso cambia por completo la estrategia, y la vuelve **más fácil**, no más difícil.

### Por qué esto es una buena noticia

No hay que hacer ingeniería inversa del ventilador. No hay que averiguar qué pin del motor corresponde a qué velocidad, ni cortar pistas, ni poner relés. El MCU ya sabe hacerlo todo.

Solo hay que **suplantar al módulo WiFi**: quitar el WBR3 y poner en su lugar un ESP corriendo ESPHome, que hable el mismo idioma serie. Para el MCU, nada cambió. Para mí, cambió todo.

Y como los dos chips solo se comunican por **cuatro cables** (3.3 V, tierra, TX y RX), no hace falta que el reemplazo encaje en la misma huella del circuito.

---

## El pinout del WBR3

Tuya publica el [datasheet del WBR3](https://developer.tuya.com/en/docs/iot/wbr3-module-datasheet?id=K9dujs2k5nriy), y ahí están los datos que importan. El módulo tiene 16 pines en dos filas de ocho, con paso de 2 mm.

De los dieciséis, solo cuatro son relevantes:

| Pin | Nombre | Función |
|-----|--------|---------|
| **8** | VCC | Alimentación 3.3 V |
| **9** | GND | Tierra |
| **15** | RXD | UART0, por donde el módulo **recibe** |
| **16** | TXD | UART0, por donde el módulo **transmite** |

El resto son GPIO de propósito general y un UART de depuración interno que no hace falta tocar.

El datasheet también trae un dato que resultaría crítico más adelante: el WBR3 consume **217 mA de media y 268 mA de pico** transmitiendo por WiFi.

---

## El reemplazo: un Wemos D1 Mini

Elegí un Wemos D1 Mini clásico, con ESP8266 y 4 MB de memoria.

![Wemos D1 Mini con ESP8266](img/wemos-d1-mini.jpg)

¿Por qué el ESP8266 y no un ESP32, que es más potente? Por **consumo**. El regulador de la placa del ventilador es un HT7833, que entrega unos 500 mA como máximo, y de ahí también se alimenta el MCU. El WBR3 original pedía 268 mA de pico; un ESP8266 pide unos 350-400 mA, que entra justo; un ESP32 puede pedir 500 mA o más, y ahí ya no hay margen.

La regla es simple: **el reemplazo tiene que caber en el presupuesto eléctrico del original**. Si no cabe, hay que alimentarlo aparte, y eso complica la instalación dentro de la carcasa.

---

## Antes de tocar nada: la advertencia que importa

Esta placa **no está aislada de la red eléctrica**.

Se nota mirando la fuente: hay un chip `PN8015M` y no hay transformador ni optoacoplador por ninguna parte. Es una fuente conmutada tipo *buck*, de las baratas y compactas. Eso significa que **el "GND" de la placa está a potencial de los 110 V**, aunque midas 3.3 V entre sus puntos.

Las consecuencias son concretas y serias:

> **Nunca conectes el cable USB del PC al ESP mientras la placa esté enchufada a la corriente.** El GND del USB queda unido al GND de la placa, y ese GND está en la red. Puedes destruir el ordenador y llevarte una descarga.

Es, con diferencia, el error que más equipos quema en este tipo de proyectos. Y es fácil de cometer, porque el impulso natural cuando algo no funciona es "voy a conectar el cable y mirar los logs".

Las reglas que seguí:

1. **Enchufada = no se toca.** Cualquier ajuste: desenchufar, esperar 30 segundos a que se descarguen los condensadores, y entonces manipular.
2. **PC y placa jamás coinciden.** Toda la depuración por WiFi.
3. **Aislar físicamente.** Sobre madera o plástico, nunca metal.
4. **Cubrir los puntos de red** —la bornera de entrada y las patas de los triacs— con cinta aislante.

Lo ideal sería un transformador de aislamiento 1:1. Si tienes acceso a uno, úsalo.

---

## Descubrir qué sabe hacer el ventilador

Con TuyaMCU no se adivinan los controles: **el propio MCU los dicta**.

El procedimiento es cargar en el ESP una configuración mínima —solo el bus serie y el componente `tuya`, sin ninguna entidad definida— y leer los registros. Al arrancar, ESPHome interroga al MCU y este responde con la lista completa de sus *datapoints*: cada función que expone, con su número y su tipo.

```yaml
uart:
  id: uart_tuya
  rx_pin: GPIO5
  tx_pin: GPIO4
  baud_rate: 9600

tuya:
  uart_id: uart_tuya
```

El UART de TuyaMCU va prácticamente siempre a **9600 baudios, 8N1**.

Cuando el enlace funcionó, apareció esto:

```
[tuya]: Datapoint 1: switch (value: OFF)
[tuya]: Datapoint 2: enum (value: 0)
[tuya]: Datapoint 3: enum (value: 0)
[tuya]: Datapoint 4: enum (value: 1)
[tuya]: Datapoint 6: enum (value: 0)
[tuya]: Datapoint 7: int value (value: 0)
[tuya]: Datapoint 15: switch (value: OFF)
[tuya]: Product: '{"p":"vavz6ge4rbfyktq9","v":"1.0.0","m":2}'
```

Siete funciones. Pero los números vienen **sin etiquetar**: nadie te dice cuál es la velocidad y cuál el temporizador.

---

## Ponerle nombre a cada número

Aquí es donde el panel de control del ventilador se vuelve el mejor documento técnico disponible.

![Panel de control del ventilador](img/panel-control-ventilador.jpeg)

Cuatro botones —`OSCILACIÓN`, `ENCENDIDO/VELOCIDAD`, `TEMPORIZADOR`, `APAGADO`— y tres grupos de indicadores: velocidades `BAJA/MEDIA/ALTA`, temporizador `0.5H/1H/2H/4H` y modos `OSCILACIÓN/NATURAL/NOCTURNO`.

El método fue grabar los registros mientras pulsaba los botones uno por uno, con pausas de diez segundos entre cada acción para que quedaran separados en el tiempo. Cada pulsación deja una línea así:

```
[tuya]: Datapoint 3 update to 1
[tuya]: Datapoint 3 update to 2
[tuya]: Datapoint 6 update to 1     [tuya]: Datapoint 7 update to 30
[tuya]: Datapoint 6 update to 2     [tuya]: Datapoint 7 update to 60
[tuya]: Datapoint 6 update to 3     [tuya]: Datapoint 7 update to 90
[tuya]: Datapoint 6 update to 4     [tuya]: Datapoint 7 update to 120
```

El temporizador se delató solo: el DP6 subía un escalón y el DP7 reflejaba los minutos.

### El detalle del temporizador

Mirando el panel, uno asume que hay cuatro tiempos: media hora, una, dos y cuatro. Pero no: **los LED se combinan en binario**. Encendiendo varios a la vez se suman.

```
0.5 + 1 + 2 + 4 = 7.5 horas
```

Son **quince escalones** de media hora, no cuatro. Y encaja perfecto con lo observado: el DP6 va de 1 a 15, y el DP7 es simplemente `DP6 × 30` minutos.

Este es el tipo de cosa que no aparece en ningún datasheet y que solo se descubre probando.

### El mapeo final

Las suposiciones basadas en el "estándar Tuya" fallaron en dos de siete. Este es el mapa real, verificado control por control contra los LED del panel:

| DP | Tipo | Función | Valores |
|----|------|---------|---------|
| 1 | switch | Encendido | ON / OFF |
| 2 | enum | **Modo** | 0 Normal · 1 Nocturno · 2 Natural |
| 3 | enum | Velocidad | 0 Baja · 1 Media · 2 Alta |
| 4 | enum | **Oscilación** | 0 Encendida · 1 Apagada |
| 6 | enum | Temporizador | 0 apagado · 1–15 = ×30 min |
| 7 | int | Minutos restantes | 30, 60, 90… |
| 15 | switch | Sin efecto visible | descartado |

Dos sorpresas dignas de mención:

- El **DP2**, que durante toda la sesión de botones no cambió ni una vez y que ya daba por inútil, resultó ser el **modo**. No cambiaba porque el modo no se controla desde el panel del ventilador, solo desde la app.
- El **DP4**, que por descarte parecía el modo, es la **oscilación** — y además con la lógica invertida: `0` es encendida.

---

## La configuración final

```yaml
esphome:
  name: ventilador-cuarto

esp8266:
  board: d1_mini

logger:

api:
  encryption:
    key: !secret api_key

ota:
  - platform: esphome
    password: !secret ota_password

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  min_auth_mode: WPA2

  manual_ip:
    static_ip: !secret ip_ventilador_cuarto
    gateway: !secret gateway
    subnet: !secret subnet

  ap:
    ssid: "Ventilador-Cuarto"
    password: !secret ap_password

captive_portal:

web_server:
  port: 80

# Cableado (330 ohm en serie en cada línea de datos):
#   D1 (GPIO5) <--[330R]-- pad 15  (el MCU transmite por aquí)
#   D2 (GPIO4) --[330R]--> pad 16  (el MCU escucha por aquí)
#   3V3 <- pad 8 VCC   /   GND <- pad 9 GND
uart:
  id: uart_tuya
  rx_pin: GPIO5
  tx_pin: GPIO4
  baud_rate: 9600

tuya:
  uart_id: uart_tuya

fan:
  - platform: tuya
    id: ventilador_cuarto
    name: "Ventilador Cuarto"
    switch_datapoint: 1

select:
  - platform: tuya
    name: "Ventilador Cuarto Velocidad"
    enum_datapoint: 3
    optimistic: true
    icon: "mdi:fan"
    options:
      0: "Baja"
      1: "Media"
      2: "Alta"

  - platform: tuya
    name: "Ventilador Cuarto Modo"
    enum_datapoint: 2
    optimistic: true
    options:
      0: "Normal"
      1: "Nocturno"
      2: "Natural"

  - platform: tuya
    name: "Ventilador Cuarto Oscilacion"
    enum_datapoint: 4
    optimistic: true
    options:
      0: "Encendida"
      1: "Apagada"

  - platform: tuya
    name: "Ventilador Cuarto Temporizador"
    enum_datapoint: 6
    optimistic: true
    options:
      0: "Apagado"
      1: "0.5 H"
      2: "1 H"
      3: "1.5 H"
      # … hasta
      15: "7.5 H"

sensor:
  - platform: tuya
    name: "Ventilador Cuarto Temporizador Restante"
    sensor_datapoint: 7
    unit_of_measurement: min
```

### Una nota sobre la velocidad

ESPHome tiene un componente `fan` para Tuya que admite un `speed_datapoint`, lo que en teoría daría una tarjeta de ventilador con velocidades integradas. **En este aparato no funcionó**: el componente y el MCU no se pusieron de acuerdo en la numeración de las velocidades.

La solución fue sacar la velocidad de la tarjeta y exponerla como un selector independiente sobre el DP3. Menos vistoso, pero funciona sin discusión. El `fan` se quedó solo con el encendido.

---

## Los tropiezos (o por qué esto llevó una tarde entera)

La parte que suele faltar en los tutoriales.

### El cruce TX/RX

El error clásico, y el que me costó más tiempo. `TX` va con `RX` y viceversa: lo que transmite un chip tiene que entrar por donde el otro escucha.

Lo traicionero es que **cuando está mal, no da ningún error**. Simplemente no pasa nada. Los registros repiten en bucle:

```
Initialization failed at init_state 0
```

Que significa "pregunté y nadie contestó", sin más pistas.

### La herramienta que lo resolvió

Lo que rompió el bloqueo fue activar el modo depuración del bus serie:

```yaml
uart:
  # ...
  debug:
    direction: BOTH
    dummy_receiver: false
    sequence:
      - lambda: UARTDebug::log_hex(direction, bytes, ':');
```

Con eso, cada byte que entra y sale queda registrado. Y la imagen fue inequívoca:

```
>>> 55:AA:00:00:00:00:FF     ← mi ESP preguntando, correctamente
                             ← silencio absoluto de vuelta
```

`55 AA` es la cabecera del protocolo TuyaMCU: mi lado estaba perfecto. **Ni un solo byte entrante** significaba que el problema estaba en el cable, no en la configuración.

Ese diagnóstico convierte "no funciona" en "el problema está en esta mitad concreta", que es un salto enorme.

### Invertir los pines sin soldador

Aquí un truco que ahorra mucho tiempo: **intercambiar TX y RX no requiere desoldar nada**. Basta con cambiarlos en el YAML y recargar por WiFi:

```yaml
rx_pin: GPIO5   # antes GPIO4
tx_pin: GPIO4   # antes GPIO5
```

El efecto es idéntico a cambiar los cables de sitio. Dos minutos en lugar de veinte, y sin riesgo de levantar un pad. Fue exactamente lo que destrabó el proyecto: a la primera recarga con los pines invertidos, apareció la lista completa de datapoints.

### El ESP que parecía muerto (y no lo estaba)

Este merece su propio apartado, porque llegué a darlo por perdido y a planear la compra de un repuesto.

En un momento el módulo dejó de responder **por completo**: ni por WiFi, ni por cable, ni forzando el modo de programación. El chip USB-serie seguía visible en el ordenador, pero el ESP8266 no daba señales de vida.

Estaba perfectamente sano. Lo que lo enmascaraba eran **dos cosas actuando a la vez**:

1. **Los cables TX/RX soldados al MCU.** En el ESP8266, `GPIO1` y `GPIO3` participan en el arranque. Con el MCU sin alimentación colgando de esas líneas, el chip no arrancaba ni aceptaba carga por USB.
2. **El puente GPIO0-GND** que se usa para forzar el modo de programación. Mientras está puesto, el chip se queda en el bootloader y **nunca ejecuta el firmware** — por eso tampoco aparecía en la red.

Cada causa por separado es conocida. Juntas, producen un cuadro idéntico al de un módulo quemado.

> **Antes de declarar muerto un ESP: déjalo completamente aislado, sin ningún cable y sin ningún puente, y reintenta.** Yo perdí una hora larga por no hacerlo.

### La alimentación en el orden correcto

Otro momento de confusión: con el módulo ya cableado a la placa pero esta desenchufada, el ESP alimentado por USB no arrancaba.

La razón es que el reguladorcito del D1 Mini —que solo recibe los 5 V del USB— estaba intentando alimentar **hacia atrás toda la placa del ventilador**: el MCU, sus condensadores, todo. No daba abasto y la tensión se hundía.

La solución es invertir el orden: **desconectar el USB, enchufar la placa a la corriente** y dejar que ella alimente al ESP, como sucederá en el funcionamiento normal. Que además es lo seguro.

---

## Decisiones que valió la pena tomar

**Mover el bus serie a GPIO5 y GPIO4 (los pines `D1` y `D2`) con puerto serie por software**, en lugar de usar los `TX`/`RX` del hardware.

A 9600 baudios el puerto por software va perfecto, y las ventajas son grandes:

- Los pines `TX`/`RX` quedan libres, así que se puede **cargar firmware y ver registros por USB aunque el módulo esté cableado al ventilador**
- Desaparece el problema de arranque del ESP8266
- Ni `GPIO4` ni `GPIO5` intervienen en el arranque

**Poner una resistencia de 330 Ω en serie en cada línea de datos.** Limita la corriente si aparece una diferencia de potencial entre los dos lados, y a esta velocidad no afecta a la señal. Un seguro barato en un circuito que no está aislado de la red.

**Cargar el firmware antes de cablear.** Módulo suelto, USB, firmware dentro, y recién entonces el soldador.

**Dejar el cableado documentado dentro del propio YAML**, en comentarios. Dentro de un año no voy a recordar qué pad iba a qué pin, y el archivo va a seguir ahí.

---

## El resultado

El ventilador aparece en Home Assistant con todo su repertorio:

| Control | Qué hace |
|---|---|
| **Ventilador Cuarto** | Encender y apagar |
| **Velocidad** | Baja · Media · Alta |
| **Modo** | Normal · Nocturno · Natural |
| **Oscilación** | Encendida · Apagada |
| **Temporizador** | De 0.5 a 7.5 horas, en pasos de media hora |
| **Temporizador Restante** | Minutos que faltan, útil para automatizaciones |

Más los sensores de diagnóstico de rigor: estado de conexión, IP, versión, tiempo encendido, señal WiFi y un botón de reinicio.

Todo local. Las órdenes ya no cruzan el océano: se resuelven dentro de casa, sin depender de que el servicio siga existiendo el año que viene. Y las actualizaciones futuras van por WiFi, sin abrir el aparato.

---

## Si vas a intentarlo

Un resumen de lo que haría distinto sabiendo lo que sé ahora:

1. **Identifica los dos chips** antes que nada. Si hay un módulo WiFi separado de un MCU, esto es TuyaMCU y el camino es este.
2. **Comprueba el aislamiento de la fuente.** Sin transformador ni optoacoplador, asume que todo está a potencial de red y actúa en consecuencia.
3. **Calcula el presupuesto de corriente** antes de elegir el módulo de reemplazo.
4. **Carga el firmware antes de soldar**, y usa pines que no sean `TX`/`RX`.
5. **Activa el debug del UART desde el principio.** Te ahorra el 90% de las conjeturas.
6. **Si no entra ningún byte, invierte los pines en el YAML** antes de tocar el soldador.
7. **El panel de botones del aparato es tu documentación.** Pulsa uno por uno mientras grabas los registros.

Y sobre todo: si un ESP parece muerto, aíslalo del todo antes de enterrarlo.
