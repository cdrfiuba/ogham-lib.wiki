# Diferencias entre los micros

Las diferencias entre el Atmega8 y la familia AtmegaX8 (Atmega48, Atmega88, Atmega168, Atmega328) hace que sea necesaria la compilación condicional.

## Registros de la UART

| Atmega88  | Atmega8 | Función | Nota |
|------------|---------|---------|------|
|UBRR0 	|  UBRRH/UBRRL | Baud rate | In Atmega8 UBRRH and UCSRC share address. Bit 7 selects register to write.|
|UCSR0C | UCSRC | Mode select | In Atmega8 UBRRH and UCSRC share address. Bit 7 selects register to write. |
|UCSR0B | UCSRB | Mode and interrupt select |	- |
|UCSR0A | UCSRA | Status | - |
|UDR0  | UDR | Data | Tx/Rx | - |
|USART_RX_vect | USART_RXC_vect | ISR | - |

## Definiciones de avr-libc:

```
/usr/lib/avr/include/avr/iom8.h
```
```
#define UCSRC   _SFR_IO8(0x20)
#define UBRRH   _SFR_IO8(0x20)
```
```
/usr/lib/avr/include/avr/iomx8.h
```
```
#define UCSR0C  _SFR_MEM8 (0xC2)
#define UBRR0   _SFR_MEM16 (0xC4)
#define UBRR0L  _SFR_MEM8 (0xC4)
#define UBRR0H  _SFR_MEM8 (0xC5)
#define UDR0    _SFR_MEM8 (0xC6)
```