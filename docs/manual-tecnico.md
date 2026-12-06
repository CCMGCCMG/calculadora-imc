# Manual Técnico

## 1. Descripción técnica
El proyecto es un script matemático sencillo ejecutado desde consola que procesa dos variables de entrada flotantes.

## 2. Tecnología utilizada
- Lenguaje Python.

## 3. Requisitos técnicos
- Python instalado y configurado en las variables de entorno.
- Terminal o editor de código fuente.

## 4. Estructura del proyecto
- README.md: presentación general.
- calculadora_imc.py: archivo principal con el código fuente.
- docs/: carpeta de manuales y recursos.
  - manual-usuario.md: instrucciones gráficas de uso.
  - manual-tecnico.md: información estructural del código.
  - img/: carpeta para almacenar capturas.

## 5. Preparación o instalación
1. Descargar la carpeta completa del proyecto.
2. Verificar la instalación de Python abriendo la terminal.
3. Abrir la carpeta raíz utilizando Visual Studio Code.

## 6. Forma de ejecución
Abrir la terminal integrada del editor y ejecutar: `python calculadora_imc.py`.

## 7. Explicación breve del funcionamiento
El programa utiliza la función nativa `input()` para capturar el texto ingresado por teclado y lo convierte a formato decimal con `float()`. Posteriormente, aplica la fórmula matemática estándar del IMC y finalmente imprime el resultado limitando los decimales utilizando la función `round()`.