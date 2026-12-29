# Diccionario de abreviaturas

Sacado de los identificadores y nombres de los objetos de vERP_2. Es un punto de partida **[vERP]**, no una norma de la plataforma. Donde hay dos significados, los da el contexto.

La documentación recomienda tener un diccionario propio, buscable y al día ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/identificadores)), e indica que vTutor trae una base de ejemplo ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-para-el-desarrollo-en-equipo)).

## Módulos y documentos

| Abr. | Significado | Abr. | Significado |
|---|---|---|---|
| VTA | venta | COM | compra |
| FAC | factura | ALB | albarán |
| PED | pedido | PRE | presupuesto, precio |
| LIN | línea | CAB | cabecera |
| DET | detalle | DOC | documento |
| MOV | movimiento | EXS | existencias |
| ABO | abono, abonado | REC | recurrente, recibida, rectificativa |
| EMI | emitida | PDT | pendiente |

## Maestros

| Abr. | Significado | Abr. | Significado |
|---|---|---|---|
| ENT | entidad | CLT | cliente |
| PRV | proveedor | CMR | comercial |
| CTT | contacto (persona, teléfono, correo) | DIR | dirección |
| ART | artículo | FAM | familia |
| ALM | almacén | SER | serie |
| EMP | empresa | DIV | división, divisa |
| FPG | forma de pago | BCO | banco |
| USR | usuario | GRP | grupo |
| PRM | permiso | IDI | idioma |
| PAI | país | PRO | provincia |
| MON | moneda | TRA | transportista, traspaso |
| CLF | clasificación | TIP | tipo |

## Contabilidad y tesorería

| Abr. | Significado | Abr. | Significado |
|---|---|---|---|
| ASI | asiento | APU | apunte |
| AUX | cuenta auxiliar | PGC | plan de cuentas |
| CCO | centro de coste | CNC | concepto |
| EJE | ejercicio | SAL | saldo |
| VTO | vencimiento | COB | cobro |
| PAG | pago | REM | remesa |
| CBA | conciliación bancaria | INM | inmovilizado |
| AMO | amortización | CON | contable, contabilizar |

## Datos e importes

| Abr. | Significado | Abr. | Significado |
|---|---|---|---|
| FCH | fecha | HOR | hora |
| TIM | fecha y hora | NUM | número |
| CAN | cantidad | IMP | importe, importar |
| BAS | base | TOT | total |
| POR | porcentaje | DTO | descuento |
| DEC | decimales | REQ | recargo de equivalencia |
| RET | retención | CUO | cuota |
| NOM | nombre | DSC | descripción |
| OBS | observaciones | EST | estado, estadística |
| CNT | contador | CLV | clave |
| OFF | desactivado | ORI | origen |

## Acciones y objetos

| Abr. | Significado | Abr. | Significado |
|---|---|---|---|
| ALT | alta | EDT | editar |
| SUP | eliminar, supervisor | VER | ver |
| SEL | selección | LOC | localizar |
| BUS | buscar | GEN | generar, general |
| ACT | actualizar | ENV | enviar |
| PRT | imprimir | CHG | cambio |
| DUP | duplicar | TO | hacia (origen y destino) |
| MEN | menú | TLB | barra de herramientas |
| BTN | botón | LAY | layout |
| TXT | texto | LST | lista |
| MAS | más opciones | VAC | vacía |
| INS | punto de inserción | MEM | en memoria |
| INI / FIN | inicio / fin | PLA | plantilla |

## Sistema

| Abr. | Significado | Abr. | Significado |
|---|---|---|---|
| APP | aplicación | CFG | configuración |
| PRS | personalización | OPC | opción |
| SCR | script | SND | senda |
| FIC | fichero | INF | informe |
| LOG | registro de actividad | TRN | transacción |
| TRZ | trazabilidad | SES | sesión |
| ERR | error | MSG | mensaje |
| PRG | pregunta | EML | correo electrónico |
| VFT | Veri*factu | TPV | terminal punto de venta |

## Campos que se repiten en las tablas de vERP

| Campo | Uso |
|---|---|
| `ID` | Código, con índice de clave única |
| `NAME` | Nombre; lo crea la plataforma y no se abrevia |
| `ALT_TIM`, `ALT_USR` | Alta: momento y usuario |
| `MOD_TIM`, `MOD_USR` | Última modificación |
| `OFF`, `OFF_TIM`, `OFF_USR` | Baja lógica: marca, momento y usuario |
