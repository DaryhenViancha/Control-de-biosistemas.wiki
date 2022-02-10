# Control de Biosistemas 

### Integrantes: 
- Carlos Stiven Rodríguez Aroca  
- Daryhen Viancha Quinchía  
- Johan Sebastian Gamba Sierra  
- María Camila Sánchez López  
- Sebastián Rodrigo Cala Gómez

# ¿En qué consiste el proyecto?

El proyecto pretende brindar un sistema embebido que sirva de apoyo al agricultor pequeño o mediano para tomar mejores decisiones y mejorar la eficiencia de su cultivo.  

Es así como el sistema propuesto aspira, por medio de una interfaz gráfica, brindar al usuario datos relevantes para el correcto cuidado de un cultivo en específico tales como:  
 
- Humedad del suelo
- Calidad del aire
- Temperatura ambiente
- Humedad del aire
- Radiación solar (Nivel de luz)

El proyecto se puede entender mediante 3 secciones o sistemas generales que se enuncian de manera breve a continuación   

<div align="center"><img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/diagramas/agricultura_precision.png"></div>  

Ahora bien el proceso que sigue el sistema embebido de manera general se describe mejor en el siguiente diagrama  

<div align="center"><img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/diagramas/flujo_proceso_general.png"></div>  

Analizando ambos diagramas se comprende que las etapas generales del proceso son: 

- Sensado de variables
- Procesamiento de los datos 
- Visualización del estado y/o control del cultivo

***Nota aclaratoria:*** En el planteamiento del proyecto se consideró el sensado del PH del cultivo, sin embargo en posteriores sesiones de desarrollo se descartó esta posibilidad por razones presupuestales y de disponibilidad del sensor.

Luego para un comprensión más detallada del proyecto se presenta un diagrama de la arquitectura que tendrá el sistema y el flujo que seguirán los datos involucrados en el proceso


<div align="center"><img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/diagramas/arquitectura_biosistemas.drawio.png"></div>  


# Componentes del proyecto
## Hardware
### ESP 32S

Para el procesamiento de datos del sistema se hará uso del chip ESP32S
<div align="center" ><img src="https://uelectronics.com/wp-content/uploads/2019/04/AR0949-ESP32S-PINOUT.jpg" width= 30%></div>  

Para más información del dispositivo se puede consultar su respectivo [Datasheet](https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/datasheets/ESP32.PDF)

### BH1750

Mediante este sensor se medirá la radiación solar (nivel de luz) presente en el cultivo

<div align="center" ><img src="https://http2.mlstatic.com/D_NQ_NP_674327-MCO31541088973_072019-O.jpg" width= 20%></div> 

Para más información del dispositivo se puede consultar su respectivo [Datasheet](https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/datasheets/BH1750.pdf) o el siguiente [Tutorial de uso](https://naylampmechatronics.com/blog/44_tutorial-modulo-sensor-de-luz-bh1750.html)

### DHT22

Mediante este sensor se medirá la temperatura y humedad del ambiente

<div align="center" ><img src="https://media.naylampmechatronics.com/266-medium_default/sensor-de-temperatura-y-humedad-relativa-dht22-am2302.jpg" width= 20%></div> 

Para más información del dispositivo se puede consultar su respectivo [Datasheet](https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/datasheets/Digital%2Bhumidity%2Band%2Btemperature%2Bsensor%2BAM2302.pdf)

### YL100

Mediante este sensor se medirá la humedad del suelo

<div align="center" ><img src="https://images.jumpseller.com/store/mactornica/5516510/1.jpg?1639444483" width= 20%></div> 

Para más información de este módulo se puede consultar la documentación que aporta el distribuidor de electrónica y tecnología [Mactrónica](https://www.mactronica.com.co/sensor-de-humedad-del-suelo-yl-100)

### MQ135

Mediante este sensor se medirá la calidad del aire presente en el cultivo

<div align="center" ><img src="https://img.joomcdn.net/2d083c59401dae94c76b2c6f033a76885ef1e470_original.jpeg" width= 20%></div> 

Para más información del dispositivo se puede consultar los siguientes Datasheets 

- [Datasheet Fabricante 1](https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/datasheets/MQ%20135/MQ135-winsen.pdf)
- [Datasheet Fabricante 2](https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/datasheets/MQ%20135/MQ135.pdf)

También si se quiere conocer el funcionamiento del dispositivo como módulo, se puede consultar la información que provee el distribuidor [Mercado Libre](https://articulo.mercadolibre.com.co/MCO-512369193-sensor-mq-135-mq135-calidad-del-aire-arduino-co2-_JM)

## Software

Para el diseño del esquemático general y la PCB del sistema se hace uso del software libre:  <a href="https://www.kicad.org/"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/59/KiCad-Logo.svg/1280px-KiCad-Logo.svg.png" width= 8%></a>

# Características deseadas en el proyecto

- El sistema debe sensar todas las variables de interés con frecuencias apropiadas según el cultivo 
- El sistema debe mantener un histórico de los datos recopilados para permitir un seguimiento de las variables
- El sistema debe aportar una interfaz donde el usuario (agricultor) pueda visualizar las variables de interés 
- El sistema debe ser capaz de controlar unos actuadores y por medio de ellos modificar los parámetros sensados
- El sistema debe actuar solo si el agricultor lo solicita
- El sistema debe alertar al agricultor en caso de identificar condiciones negativas para el cultivo


# Desarrollo 
## Diseño 

El diseño del proyecto contempla la implementación de los sensores mediante módulos toda vez que al estar aplicado al control de un ambiente es necesario ubicar los sensores en diferentes ubicaciones del mismo.


***Nota aclaratoria:*** La etapa de potencia se detalla en una subsección más adelante  

De la misma manera y bajo el mismo argumento se contempla el diseño de una PCB central encargada del procesamiento de los datos recopilados a través de los módulos de sensado y una PCB complementaria encargada del manejo de actuadores en el sistema. 
  
Mediante KiCad se realiza el diseño del esquemático general de conexiones del sistema como 

- Para la PCB de sensado y procesamiento de datos 

<div align="center" ><img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Recursos/imagenes_wiki/esq_gnral.png" width = 80%></div> 

- Para la PCB de actuación

<div align="center" ><img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Recursos/imagenes_wiki/esq_gnral_reles.png" width = 80%></div> 

Luego con base en los esquemáticos se realiza el diseño real de las PCB para visualizar la mejor organización de sus componentes y poder pasar a la fase de fabricación de las mismas, así pues se tienen los diseños de las dos PCB (central y complementaria) a continuación 

- Para la PCB de procesamiento y sensado 

<div align="center" ><img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Recursos/imagenes_wiki/PCB-ESP32S.png" width = 40%> <img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Recursos/imagenes_wiki/PCB-ESP32S_2.png" width = 40%></div> 

- Para la PCB de actuación

<div align="center" ><img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Recursos/imagenes_wiki/PCB-ESP32S_reles.png" width = 40%> <img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Recursos/imagenes_wiki/PCB-ESP32S_reles2.png" width = 40%></div> 


### Etapa de Potencia

Para la etapa de potencia se emplearon 2 circuitos reguladores con su correspondiente etapa de acople y de revisión de estado. La primera etapa de regulación a 5V, consiste en un integrado Lm 7805 y un impulsor de corriente, realizado con el fin de ampliar el rango de corriente del circuito a partir de un TIP 42C de 6 A .Finalmente la segunda etapa de regulación a 3.3V realizada por medio de un integrado 1117-3.3. El esquema implementado se evidencia a continuación:

<div align="center" ><img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Simulaciones/Etapa_Potencia/Imagenes/Etapa_pot.jpeg"></div> 
Con el fin de simular el funcionamiento de la etapa propuesta, se realizo la simulación para varios tipos de escenarios para los cuales se comprobo el rendimiento satisfactorio del sistema implementado.

***En vacío:***

<div align="center" ><img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Simulaciones/Etapa_Potencia/Imagenes/Etapa_pot_Vacio.jpeg"></div> 

***Impedancia media:***


<div align="center" ><img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Simulaciones/Etapa_Potencia/Imagenes/Etapa_pot_baja_impedancia_med.jpeg"> <img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Simulaciones/Etapa_Potencia/Imagenes/Etapa_pot_baja_impedancia_med_2.jpeg"></div> 

***Baja impedancia:***



<div align="center" ><img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Simulaciones/Etapa_Potencia/Imagenes/Etapa_pot_baja_impedancia.jpeg"> <img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Simulaciones/Etapa_Potencia/Imagenes/Etapa_pot_baja_impedancia_2.jpeg"></div> 


## Cotizaciones

Una vez realizado el diseño de la PCB se procede a buscar diferentes opciones de fabricantes para poder optimizar los recursos disponibles para el proyecto, de esta manera se obtuvieron las siguientes alternativas para la manufactura de las PCB 

- Fabricante 1:   
<a href="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Cotizaciones%20PCB/COT_MICROCIRCUITOS.pdf"><img src="https://pcbmicrocircuitos.com/wp-content/uploads/2016/12/logo-microcircuitos.png" ></a>  

- Fabricante 2:   
<a href="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Cotizaciones%20PCB/COT_SEED_TECH.pdf"><img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Recursos/imagenes_wiki/logo_seed_tech.png" ></a> 

- Fabricante 3:   
<a href="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Cotizaciones%20PCB/COT_CIRCUITOS%26DISE%C3%91OS.pdf"><img src="https://xn--circuitosydiseos-kub.com/imagenes/logo.png" width = "18%" ></a>




## Elaboración PCB

Una vez realizado el proceso de cotización y analizando costos, tiempos de espera y demás factores se optó por el fabricante 3 el cual de acuerdo a los tiempos estipulados elaboró y entregó un prototipo de cada tarjeta diseñada  

<div align="center" ><img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Recursos/imagenes_wiki/pcb-elab1.jpeg" width= 18% > <img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Recursos/imagenes_wiki/pcb-elab2.jpeg" width= 19% ></div> 

De acuerdo a los diseños realizados y en paralelo a la elaboración de la PCB se realizó la compra de todos los componentes que conforman las tarjetas de procesamiento y control en los siguientes establecimientos  

<div align="center" ><a href="https://www.sigmaelectronica.net/"><img src="https://www.sigmaelectronica.net/wp-content/uploads/2017/05/logo-sigma-alto80px.png" width = 20% ></a> <a href="https://www.zamux.co/"><img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Recursos/imagenes_wiki/zamux_logo.png" width = 20% > </a> <a href="https://electronilab.co/"><img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Recursos/imagenes_wiki/logo_el.png" width = 20% > </a> <a href="https://www.mactronica.com.co/"><img src="https://images.jumpseller.com/store/mactornica/store/logo/logo_mactronica.png?1613864791" width = 20% > </a> <a href="https://ja-bots.com/"><img src="https://ja-bots.com/wp-content/uploads/2019/02/cropped-Logo-Ja-Bots-02-600x145.png" width = 20% > </a></div> 

Una vez se reunieron todos los componentes y las pcb, se procedió a soldar los elementos obteniendo los siguientes resultados 

<div align="center" ><img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Recursos/imagenes_wiki/pcb_elem1.jpeg" width = 40% ><img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Recursos/imagenes_wiki/pcb_elem2.jpeg" width = 40% > <img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Recursos/imagenes_wiki/pcb_elem3.jpeg" width = 40% ></div> 

## Programación Sensores

De forma paralela a la construcción y elaboración de las PCB se realizó la prueba y caracterización de los sensores, así pues se tiene 

### BH1750

En el link se puede observar el [Código Utilizado](https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Programaci%C3%B3n/BH1750/BH1750.ino)

### MQ135

En el link se puede observar el [Código Utilizado](https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Programaci%C3%B3n/MQ135.ino)

### YL100

En el link se puede observar el [Código Utilizado](https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Programaci%C3%B3n/YL-100.ino)

### Integración sensado con Firebase 

Primer intento [v1.0](https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Programaci%C3%B3n/Prueba_Proyecto.ino)


Segundo intento [v2.0](https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Programaci%C3%B3n/Embebidos.ino)

<div align="center"><img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/Recursos/imagenes_wiki/prueba_prog.jpeg" width = 95% ></div>

## Mockup Aplicación

<div align="center"><img src="https://github.com/DaryhenViancha/Control-de-biosistemas/blob/main/diagramas/mockup.png" width = 50% ></div>