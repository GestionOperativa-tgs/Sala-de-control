# Sala de control

Simulador de operación de plantas compresoras con pantalla HMI según ISA-101. Desarrollo de Gestión Operativa. Incluye PC Tratayén y PC Salliqueló.

Abrí `index.html` en el navegador: no necesita instalación ni servidor.

## Aviso

Aplicación con fines educativos. Se usaron como referencia modelos reales de plantas compresoras para garantizar el rigor técnico del desarrollo. No está conectada a ningún sistema de operación, no muestra datos en tiempo real y no reemplaza los procedimientos, la capacitación ni las habilitaciones de planta.

## Criterios de pantalla (ISA-101)

| Elemento | Representación |
|---|---|
| Fondo y proceso | Grises. Línea gris oscuro con presión; gris claro despresurizada |
| Válvula abierta | Gris |
| Válvula cerrada | Blanca |
| Válvula en carrera | Mitad gris, mitad blanca |
| Equipo en marcha | Gris oscuro (turbina, compresor, aeroenfriadores) |
| Equipo detenido | Blanco |
| Alarma prioridad 1 | Rojo, cuadrado con "1" |
| Alarma prioridad 2 | Naranja, triángulo con "2" |
| Alarma prioridad 3 | Amarillo, triángulo invertido con "3" |
| Alarma sin reconocer | Titila hasta pulsar "Reconocer alarmas" |
| Alarma normalizada sin reconocer | Queda en la lista hasta reconocerla |
| Guía del modo instrucción | Recuadro punteado azul, solo en modo guiado |

El color se usa únicamente ante eventos. Los valores fuera de rango se resaltan con el color de la prioridad que corresponde.

## Secuencia de puesta en servicio

1. Habilitar PM 1001, 1002 y 1090 (solo Tratayén).
2. Barrer y presurizar el colector de succión.
3. Barrer y presurizar los separadores.
4. Barrer y presurizar el colector de descarga.
5. Abrir el reciclo de planta.
6. Habilitar los separadores.
7. Barrer y presurizar el TC.
8. Abrir entrada y salida de planta.
9. Abrir entrada y salida del TC.
10. Arrancar el TC y encender los aeroenfriadores.
11. Cerrar el reciclo de planta.
12. Cerrar el by-pass de planta.
13. Aumentar la carga del TC.

## Reglas de operación

| Tema | Criterio |
|---|---|
| Barrido | Venteo abierto primero, después la válvula de presurización. Unos 5 kg/cm² durante 5 minutos de planta |
| Presurización | Se cierra el venteo de a poco (100%, 50%, cerrado) hasta quedar solo presurizando |
| Sin barrer | El aire atrapado eleva la temperatura de la cañería (alarma prioridad 1) y termina en falla |
| Válvulas principales | Diferencial máximo de 2 kg/cm² |
| Entrada y salida de planta | No abren hasta que toda la planta esté barrida y presurizada |
| Permisivos del TC | Entrada y salida abiertas, venteos cerrados, al menos un separador habilitado, tramos barridos y presurizados |
| ASV | Automática: empieza abierta, cierra conforme hay caudal y abre si falta |
| Reciclo de planta | Abierto para ecualizar en el arranque. La carga no sube hasta cerrarlo |

## Dónde ajustar valores

Todo está en `index.html`: `PLANTS` (valores y tags por planta), `V` (válvulas), `SEC` (tramos de barrido), `STEPS` (secuencia), `cond()` (alarmas y prioridades) y `step()` (modelo físico y protecciones).
