# Conversor de Monedas Java 17

Bienvenido a tu **Conversor de Monedas Java 17**, una aplicación sencilla pero potente que lleva la tradición de las calculadoras de bolsillo al mundo moderno. Olvídate de capturas de pantalla: aquí va todo limpio y directo.

---

## 📜 Descripción

Este programa permite transformar importes entre dos monedas a elección, usando una API externa para obtener tasas en tiempo real y Gson para manejar JSON con la fiabilidad clásica de Java.

---

## ✨ Características

- **Interfaz de consola ágil**: pide base, destino y cantidad, y devuelve el resultado al instante.
- **Tasas actualizadas en tiempo real**: conecta con una API REST y extrae datos precisos.
- **Validación de entrada**: comprueba símbolos de moneda y cantidades numéricas antes de convertir.
- **Multiples conversiones**: repite operaciones hasta que decidas salir escribiendo `SALIR`.
- **JSON a objetos Java**: Gson traduce la respuesta de la API a tus clases sin complicaciones.

---

## 🛠 Tecnologías

- **Java 17**
- **Gson** (Google)
- **HttpClient de Java 11+**

---

## 🚀 Instalación y ejecución

1.  **Clonar el repositorio:**
    ```bash
    git clone [https://github.com/Gisl4/conversor_de_monedas.git](https://github.com/Gisl4/conversor_de_monedas.git)
    cd [Consersorr de  Moneadas]
    ```

2.  **Compilar el proyecto:**
    Si estás usando un sistema de construcción como Maven o Gradle, utiliza el comando correspondiente (ejemplo para Maven):
    ```bash
    mvn clean install
    ```
    Si no estás usando un sistema de construcción, puedes compilar los archivos `.java` manualmente:
    ```bash
    javac src/*.java Modelo/*.java Metodos/*.java Principal.java
    ```

3.  **Ejecutar el programa:**
    Si usaste Maven:
    ```bash
    mvn exec:java -Dexec.mainClass="Principal"
    ```
    Si compilaste manualmente:
    ```bash
    java Principal
    ```

    El programa te guiará para ingresar las monedas y el monto a convertir.

## Uso

Al ejecutar el programa, se te pedirá que ingreses el símbolo de la moneda base, el símbolo de la moneda de destino y el monto que deseas convertir. El programa mostrará el resultado de la conversión. Puedes realizar más conversiones hasta que escribas "SALIR".

## Dependencias

* [Gson](https://github.com/google/gson) - Para la manipulación de JSON. Asegúrate de incluir la dependencia en tu sistema de construcción (si lo usas) o de tener el JAR en el classpath al compilar y ejecutar.

---

## 📄 Licencia

© 2025 Gisell López  
Este proyecto está bajo la **MIT License**. Consulta el archivo [LICENSE](LICENSE) para más detalles.
