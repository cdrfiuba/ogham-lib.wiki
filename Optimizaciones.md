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

Sin optimización

```