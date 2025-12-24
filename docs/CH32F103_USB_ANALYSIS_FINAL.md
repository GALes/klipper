# CH32F103 USB Analysis - Final Report
## Date: December 24, 2025

## CONCLUSIÓN: USB NO COMPATIBLE

El CH32F103 tiene diferencias de hardware en el periférico USB que no son 
compatibles con el driver USB de Klipper sin modificaciones profundas.

## Pruebas Realizadas (Todas Fallidas)
1. EP0 size aumentado a 64 bytes
2. BTABLE configuración explícita
3. Secuencia de reset como Maple bootloader
4. ISR con save/restore de estados RX/TX
5. PMA con direcciones fijas estilo Maple
6. Con y sin soft disconnect
7. Sin bootloader (flash directo a 0x08000000)

## Error Consistente
```
device descriptor read/64, error -32 (EPIPE)
```

## Referencia
- Maple DFU bootloader: FUNCIONA en el mismo hardware
- Klipper USB: FALLA siempre

## Alternativas
1. UART: Comunicación serial via PA9/PA10
2. Chip genuino: Reemplazar por STM32F103 real
3. CAN: Si el hardware lo soporta

## Archivos Modificados (para referencia)
- src/stm32/usbfs.c
- src/generic/usb_cdc_ep.h
