

# Teclado Qimera
Archivos de diseño, modelos 3D y firmware ZMK para el teclado Qimera

## ¡Algunas fotos de mi montaje!
![](./images/qimera_fully_assembled.png)
![](./images/qimera_PCB_art.png)
![](./images/qimera_tented.png)
![](./images/qimera_travel_case.png)
![](./images/qimera_compact.png)
![](./images/qimera_chair_mount.png)

## Componentes para el montaje
Para esta sección, daré por sentado que ya cuentas con una estación de soldadura básica. De no ser así, te recomiendo conseguir un buen soldador, alambre de estaño (libre de plomo si es posible), extractor de humos, flux para soldar, mopa de soldadura y/o bomba desoldadora (para corregir errores durante la soldadura).

- PCB: Diseñé una PCB reversible personalizada para este teclado. Hay algunas opciones para acceder a los archivos de diseño:
    - Pedí mis PCBs a OSH Park porque quería que tuvieran un look genial con núcleo negro y máscara de soldadura transparente (échale un vistazo a su servicio '[AfterDark](https://blog.oshpark.com/2019/10/10/introducing-our-after-dark-black-fr-4-service/)') para que las capas de cobre que contienen el cableado y el arte sean visibles. Puedes pedir directamente desde mi [proyecto compartido](https://oshpark.com/shared_projects/fcaigPYl) en el sitio web de OSH Park.
    - Si prefieres usar otro proveedor, puedes encontrar los archivos Gerber comprimidos en la carpeta `pcbs`.
    - Si te manejas bien diseñando PCBs, puedes personalizarla tú mismo abriendo el archivo en KiCad o cualquier otro software compatible. Encontrarás los archivos del proyecto de KiCad en la carpeta `pcbs`.

- Componentes funcionales: Los siguientes componentes los pedí directamente de [typeractive.xyz](https://typeractive.xyz)
    - Switches para teclas - cant. 54
        - **NOTA:** La PCB está diseñada específicamente para switches Kailh Choc v1. Yo personalmente usé los switches Kailh Pro Red.
    - MCU NiceNano v2 - cant. 2
    - Zócalos para soldadura fácil EZ para MCU - cant. 2 (un par de zócalos para cada MCU)
    - Teclas low profile Kailh - cant. 54 (¡asegúrate de incluir al menos dos teclas de reposición si las necesitas!)
    - Zócalos hotswap Kailh - cant. 54
    - Conector de batería JST 2.0 en ángulo recto - cant. 2
    - Switch SMD SPDT (Encendido/Apagado) - cant. 2
    - Switch momentáneo para reiniciar la MCU - cant. 2
    - Diodos SMD - cant. 54
    - Pies para inclinación (tent) - cant. 4
        - **NOTA:** En lugar de obtener estos pies de inclinación de typeractive, conseguí unos [soportes MagSafe para iPhone](https://www.amazon.com/dp/B0C22V8WSF?th=1) que vienen con un anillo magnético que se puede pegar en la parte inferior de la carcasa. Esto ofrece más flexibilidad para las opciones de montaje del teclado. También compré un [disco MagSafe con un agujero para tornillo de 1/4 de pulgada](https://www.amazon.com/dp/B0CQM8L1ZQ) y algunas [monturas de abrazadera para cámara](https://www.amazon.com/dp/B0CB5JKTBH?th=1), para poder montarlo en mi silla y disfrutar de la máxima comodidad. (ver la última foto arriba)
    - Baterías - cant. 2
        - Puedes comprar cualquiera de las dos baterías (la de 750mAh o la de 110mAh) en typeractive y encajarán bien en la carcasa.
        - **NOTA:** Elegí no comprar ninguna de las baterías mencionadas anteriormente. En su lugar, conseguí [estas de 1800mAh](https://www.amazon.com/gp/product/B09726K2LC) porque quería que la duración de la batería fuera de 'años' y no de semanas :P

- Carcasa del teclado:
    - Para este montaje, elegí una carcasa cortada por láser fácil de ensamblar, ordenada en [SendCutSend](https://sendcutsend.com).
    - Puedes encontrar tres archivos de diseño en la carpeta `cases`:
        - **Placa superior** (`cases/Qimera top plate.dxf`): Recomiendo hacerla en acero dulce de 0.8mm a 1.2mm de grosor. El grosor de esta placa es CRÍTICO, porque si es más gruesa, los switches Kailh Choc no encajarán correctamente en la placa superior. También puedes elegir un acabado específico. Yo opté por un recubrimiento de 'Zinc Negro' para que se vea un poco más bien. :)
        - **Placa de batería** (`cases/Qimera battery plate.dxf`): La hice con acrílico transparente de 4.5mm de grosor para que el teclado tenga un respaldo transparente y se pueda ver el arte de la PCB.
        - **Placa inferior** (`cases/Qimera bot plate.dxf`): La hice con acrílico transparente de 3mm de grosor para que el teclado tenga un respaldo transparente y se pueda ver el arte de la PCB.

- Estuche de viaje:
    - Puedes encontrar el estuche de viaje en `cases/Qimera travel case.stl` y puede imprimirse con cualquier impresora 3D convencional.
    - El estuche de viaje está diseñado con algunas cintas/bucles en los lados, por las que puedes pasar una correa de velcro para asegurar las dos mitades del teclado juntas y evitar que se caigan.

# Aspectos importantes a tener en cuenta
## ¡LEÉ ESTO MUY CUIDADOSAMENTE ANTES DE EMPEZAR CON EL MONTAJE!!!
- La PCB es reversible y requiere precaución extra al soldar componentes:
    - **Para los diodos, el interruptor de encendido y el interruptor de reinicio:**
        - Asegúrate de que todos estos se suilden en el MISMO lado de la PCB. A partir de ahora, este lado se definirá como la **CARA INFERIOR de cada PCB**. Si se suelda en la cara superior, existe la posibilidad de que la placa superior de la carcasa no se asiente correctamente entre la PCB y los switches.
        - Además, asegúrate de alinear correctamente los diodos al soldarlos, es decir, que la línea del diodo coincida con la línea de la silkscreen donde lo vas a soldar.

    - **Para la MCU:**
        - La MCU debe colocarse "con la cara hacia arriba" (es decir, el lado con los microchips de la MCU debe mirar hacia arriba en el teclado, consulta las fotos anteriores como referencia).
        - Si crees que ya estás listo para soldar la MCU ahora, **¡ALTO!!**
        - Dado que el patillaje de la MCU está diseñado para ser reversible, las conexiones reales de filas y columnas del teclado están conectadas a la línea de vías en el lado interior de la MCU y no donde se sueldan los pines reales de la MCU.
        - Por lo tanto, para hacer realmente las conexiones, hay un conjunto de puentes (jumpers) conectados a cada pin de la MCU (ver las estructuras en la imagen a continuación marcadas en ROJO).
        - TODOS estos jumpers deben conectarse en la **CARA SUPERIOR de cada PCB** con una pequeña cantidad de estaño de más que haga puente entre las dos partes metálicas de color dorado.
            - **¡ADVERTENCIA!!:** Este es el paso más CRUCIAL y debes tener MUCHO CUIDADO al soldar el jumper, ya que un pequeño golpe accidental del soldador o un poco de estaño de más podría hacer que el estaño desborde hacia el agujero del pin de la MCU en el lateral, lo que dificultaría las cosas al soldar el zócalo de la MCU más tarde.
            - **NOTA:** aquí la **CARA SUPERIOR** se refiere al lado de la PCB opuesto al que tiene soldados los diodos, el interruptor de encendido y el de reinicio.
        - Después de este paso tedioso e importante, comienza a colocar la MCU en el zócalo soldando primero el zócalo en su lugar, luego colocando los pines mill-max y, finalmente, colocando la MCU encima y soldándola al zócalo.
        - Asegúrate de que la MCU sea extraíble del zócalo y, a continuación, vuelve a fijarla presionándola con firmeza.

    - **Para el conector de batería JST 2.0:**
        - Asegúrate de soldar el conector de batería en la cara inferior de las PCB correspondientes (el mismo lado que los diodos, el interruptor de encendido y el de reinicio).
        - Después de soldar el conector de batería, notarás jumpers similares a los cercanos a la MCU. Estos aseguran que la batería se conecte con la polaridad correcta cuando gires una de las PCB para usarla en la otra mitad del teclado.
        - Haz lo mismo para conectar los jumpers cerca del conector de batería, pero esta vez los jumpers deben hacer puente en la **CARA INFERIOR de cada PCB** (la cara inferior siendo el mismo lado con los diodos, el interruptor de encendido y el de reinicio).

![](./images/qimera_pcb_jumpers.png)

# Compilación y flasheo del firmware ZMK
Para facilitar su uso, también incluyo mi configuración de ZMK. Dado que cambio mi configuración personal muy a menudo, te recomiendo hacer clic en el submódulo `zmk-config-qimera` y hacer fork de ese repositorio para crear tu propia copia de la configuración.

- Ahora puedes editar la configuración directamente y las acciones de GitHub compilarán el firmware para tu configuración, o puedes usar una herramienta de edición de keymap como [esta](https://nickcoutsos.github.io/keymap-editor/) y conectarla con tu repositorio bifurcado para cambiar el keymap. Una vez compilado el firmware, aparecerá en la pestaña `Actions` del repositorio y podrás descargarlo desde allí.
- Conecta la mitad izquierda del teclado a tu computadora mediante un cable USB-C, presiona dos veces el botón de reinicio para poner la MCU NiceNano en modo bootloader y, a continuación, arrastra y suelta el firmware UF2 compilado para la mitad izquierda del teclado.
- Haz lo mismo con la mitad derecha.
- Después de encender el teclado por primera vez, presiona el botón de reinicio en ambas mitades simultáneamente y deberían emparejarse entre sí.
- Luego, puedes proceder a emparejar el teclado por bluetooth con el dispositivo que prefieras.

# ¡Disfruta escribiendo y personalizando tu nuevo teclado Qimera! :D
