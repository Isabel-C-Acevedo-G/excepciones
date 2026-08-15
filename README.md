# Actividad 5
## Python Intermedio: Manejo de Excepciones


## Estructura del proyecto

📁 EXCEPCIONES
│
├── 📁 ejemplos
│   ├── 📄 else.py
│   ├── 📄 excepcion_personalizada.py
│   ├── 📄 excepciones_especificas.py
│   ├── 📄 finally.py
│   ├── 📄 raise.py
│   ├── 📄 try_except.py
│   └── 📄 validacion_datos.py
│
├── 📁 reto
│   └── 📄 dividir_numeros.py
│
├── 📁 capturas
│   ├── 🖼️ Reto_1.png
│   └── 🖼️ Reto_2.png
│
└── 📄 README.md

¿Qué son las excepciones?

Las excepciones son errores que pueden producirse durante la ejecución
de un programa. Python permite controlar estas situaciones utilizando
estructuras de manejo de excepciones.

Diferencia entre except, else y finally

except: Se ejecuta cuando ocurre una excepción.

else:Se ejecuta únicamente cuando no ocurre ninguna excepción.

finally: Se ejecuta siempre, independientemente de que ocurra una excepción.

Excepciones específicas: En los ejemplos se trabajan excepciones como:

ValueError
ZeroDivisionError
FileNotFoundError
raise

La raise  me permite lanzar una excepción de manera deliberada.

Validación de datos: Esta validación me permite comprobar que los datos introducidos 
cumplan las condiciones necesarias antes de continuar con el procesamiento.

Excepciones personalizadas: Python permite crear excepciones propias mediante clases que heredan de
Exception.

Reto dividir_numeros

El reto solicita dos números al usuario, los convierte a enteros,
realiza la división y controla ValueError y ZeroDivisionError.

También utiliza finally para mostrar:

"Operación finalizada"

Reflexión personal

El manejo de excepciones son importante porque nos permite controlar situaciones
inesperadas durante la ejecución de un programa. En lugar de permitir que
el programa termine abruptamente, podemos mostrar mensajes claros y
ayudar al usuario a corregir los datos ingresados.

Tambien comprendí la diferencia entre except, else y
finally, además de la utilidad de raise, la validación de datos y las
excepciones personalizadas.