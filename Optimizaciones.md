# Optimizaciones

* **Tipo:** Funciones inline
* **Compilador/versión:** gcc version 4.3.5 (GCC)
* **Parámetros de compilación:** --
* **Condiciones:** --
* **Diagnóstico:**

En este caso quise hacer una función a la que le pueda pasar un puerto y un número de pin y encienda ese bit. Después probé compilarla con distintos niveles de optimización y esto fue lo que obtuve:
Código original en C:

```
#include <avr/io.h>

void set(volatile uint8_t *port, uint8_t pin)
{
    *port |= 1<<pin;
}

void main(void)
{
    set(&PORTC, PIN7);  // llamado a la función
}
```
Listado del assembler de salida:

## Sin optimización:

```
.file   "prueba.c" 
__SREG__ = 0x3f
__SP_H__ = 0x3e
__SP_L__ = 0x3d
__CCP__  = 0x34
__tmp_reg__ = 0
__zero_reg__ = 1
    .text
.global set
    .type   set, @function
set:
    push r29
    push r28
    rcall .
    push __tmp_reg__
    in r28,__SP_L__
    in r29,__SP_H__
/* prologue: function */
/* frame size = 3 */
    std Y+2,r25
    std Y+1,r24
    std Y+3,r22
    ldd r30,Y+1
    ldd r31,Y+2
    ld r24,Z
    mov r20,r24
    ldd r24,Y+3
    mov r18,r24
    ldi r19,lo8(0)
    ldi r24,lo8(1)
    ldi r25,hi8(1)
    mov r0,r18
    rjmp 2f
1:  lsl r24
    rol r25
2:  dec r0
    brpl 1b
    or r24,r20
    ldd r30,Y+1
    ldd r31,Y+2
    st Z,r24
/* epilogue start */
    pop __tmp_reg__
    pop __tmp_reg__
    pop __tmp_reg__
    pop r28
    pop r29
    ret
    .size   set, .-set
.global main
    .type   main, @function
main:
    push r29
    push r28
    in r28,__SP_L__
    in r29,__SP_H__
/* prologue: function */
/* frame size = 0 */
    ldi r24,lo8(53)
    ldi r25,hi8(53)
    ldi r22,lo8(7)
    rcall set    // <<<<<<<<<<<<<< llamado a la función
/* epilogue start */
    pop r28
    pop r29
    ret
    .size   main, .-main
```

## Optimización -O1

```
.file   "prueba.c" 
__SREG__ = 0x3f
__SP_H__ = 0x3e
__SP_L__ = 0x3d
__CCP__  = 0x34
__tmp_reg__ = 0
__zero_reg__ = 1
    .text
.global set
    .type   set, @function
set:
/* prologue: function */
/* frame size = 0 */
    movw r30,r24
    ld r18,Z
    ldi r24,lo8(1)
    ldi r25,hi8(1)
    rjmp 2f
1:  lsl r24
    rol r25
2:  dec r22
    brpl 1b
    or r18,r24
    st Z,r18
/* epilogue start */
    ret
    .size   set, .-set
.global main
    .type   main, @function
main:
/* prologue: function */
/* frame size = 0 */
    ldi r24,lo8(53)
    ldi r25,hi8(53)
    ldi r22,lo8(7)
    rcall set    // <<<<<<<<<<<<<< llamado a la función
/* epilogue start */
    ret
    .size   main, .-main
```

## Optimización -O2

```
.file   "prueba.c" 
__SREG__ = 0x3f
__SP_H__ = 0x3e
__SP_L__ = 0x3d
__CCP__  = 0x34
__tmp_reg__ = 0
__zero_reg__ = 1
    .text
.global set
    .type   set, @function
set:
/* prologue: function */
/* frame size = 0 */
    movw r30,r24
    ld r18,Z
    ldi r24,lo8(1)
    ldi r25,hi8(1)
    rjmp 2f
1:  lsl r24
    rol r25
2:  dec r22
    brpl 1b
    or r18,r24
    st Z,r18
/* epilogue start */
    ret
    .size   set, .-set
.global main
    .type   main, @function
main:
/* prologue: function */
/* frame size = 0 */
    sbi 53-32,7   // <<<<<<<<<<<<<< el llamado a la función fue reemplazado
/* epilogue start */
    ret
    .size   main, .-main
```