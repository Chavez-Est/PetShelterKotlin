# 🐾 Proyecto PetShelter - POO en Kotlin

**Estudiante:** Esthefany Chávez  
**Fecha:** 02/08/2026

## 📖 Descripción del Proyecto
El programa PetShelter es un sistema de gestión diseñado para administrar un refugio de mascotas de manera organizada y segura. Su función principal es permitir el registro de animales (como perros y gatos), controlar su estado de salud, calcular los costos mensuales de manutención según la especie, y gestionar todo el proceso de adopción mediante contratos formales. También, mantiene un inventario único y centralizado de todas las mascotas disponibles en el refugio, evitando duplicidades o pérdidas de información. En resumen, es una aplicación que simula la operación real de un refugio, aplicando los principios de la Programación Orientada a Objetos para que el código sea limpio, escalable y fácil de mantener.

---

## 🧠 Preguntas de Reflexión sobre la POO en Kotlin

Responde extensamente a cada una de las siguientes preguntas demostrando lo aprendido en la actividad:

### 1. ¿Por qué usamos una clase abstracta `Mascota` en lugar de una clase normal?
Usamos una clase abstracta Mascota porque en la realidad no existe una "mascota genérica" sin especie. No tiene sentido crear un objeto que sea simplemente una mascota, porque no sabríamos qué sonido hace, qué come ni cuánto cuesta mantenerla. La clase abstracta funciona como una plantilla o un contrato base que define las características comunes de todos los animales (como el id, nombre, edad y estadoSalud), pero deja los comportamientos específicos para que cada subclase los defina.
Los métodos abstractos como hacerSonido() y calcularCostoManutencionMensual() cumplen un papel fundamental: obligan a que Perro y Gato implementen su propia versión de estos métodos. Si Mascota fuera una clase normal, podríamos instanciarla directamente sin sonido ni cálculo de costo definido, lo que rompería la lógica del programa. Gracias a abstract, Kotlin nos protege de ese error en tiempo de compilación, asegurando que solo se creen instancias de tipos concretos y completos.

### 2. ¿Cómo ayudó la Encapsulación (`protected set`) a proteger el estado de salud de los animales?
La encapsulación mediante protected set fue clave para proteger la integridad de los datos de las mascotas. Al declarar var estadoSalud: EstadoSalud con un setter protegido, logramos que esta propiedad sea de lectura pública pero de escritura restringida. Esto significa que cualquier parte del programa puede consultar en qué estado está una mascota, pero no puede cambiarlo directamente desde fuera.
Si estadoSalud fuera completamente pública, cualquier clase podría modificarlo libremente con algo como mascota.estadoSalud = EstadoSalud.ADOPTADO, sin importar si el animal aún está en tratamiento médico o si nunca pasó por un proceso de validación. Esto abriría la puerta a errores graves, inconsistencias de datos y lógica de negocio rota. En cambio, al forzar el uso del método cambiarEstadoSalud(), garantizamos que cada cambio se realice de forma controlada, permitiendo en el futuro agregar validaciones, logs o notificaciones en un solo punto del código.

### 3. ¿De qué manera el Polimorfismo simplificó el cálculo del costo de manutención mensual en el refugio?
El polimorfismo simplificó enormemente el cálculo de costos porque nos permitió tratar a todos los animales de forma uniforme desde el código que los utiliza, sin importar su especie específica. En el método mostrarInventario() del RefugioCentral, simplemente iteramos sobre la lista de mascotas y llamamos a m.calcularCostoManutencionMensual(). En ese momento, Kotlin automáticamente ejecuta la versión correcta del método: si la mascota es un Perro, calcula según el tamaño de la raza; si es un Gato, calcula según si vive dentro o fuera de casa.
Sin polimorfismo, el ciclo for se habría convertido en un desastre de condicionales anidados, algo como if (m is Perro) { ... } else if (m is Gato) { ... }, repitiendo lógica en cada parte del programa que necesite calcular costos. Eso violaría el principio de responsabilidad única y haría el código imposible de mantener. Gracias al polimorfismo y a override, cada clase sabe cómo calcular su propio costo, y el refugio solo necesita pedírselo.

### 4. ¿Qué ventajas ofreció la `Sealed Class` (`ResultadoAdopcion`) en lugar de usar un simple `String` o un número de error?
Usar una Sealed Class para modelar el resultado de la adopción nos dio una seguridad y robustez que un simple String o un código numérico nunca podrían ofrecer. Al definir ResultadoAdopcion como sellada, Kotlin conoce de antemano todos los posibles resultados: únicamente puede ser Exito o Rechazado. Esto es extremadamente poderoso cuando usamos la expresión when, porque el compilador puede verificar en tiempo de compilación que estamos manejando todos los casos posibles.
Si usáramos un String, cualquier valor podría pasarse como resultado ("aprobado", "Aprobado", "ok", "error", etc.), generando inconsistencias y obligándonos a adivinar qué textos son válidos. Con la sealed class, cada caso tiene su propia estructura de datos tipada: Exito trae consigo la mascota, el adoptante y el código de contrato; Rechazado trae el motivo. Además, si en el futuro agregamos un tercer estado (por ejemplo, PendienteRevision), Kotlin nos avisará inmediatamente de todos los lugares donde falta manejar ese nuevo caso, evitando bugs silenciosos.

### 5. ¿Por qué el refugio se diseñó utilizando un `object` (Singleton)?
El refugio se diseñó como un object porque en la lógica del negocio solo debe existir un único refugio central. Un refugio no es algo de lo que queramos tener múltiples copias independientes, porque todas las mascotas, adopciones e inventarios deben compartirse en un solo lugar.
Si RefugioCentral fuera una clase normal y distintas partes del programa crearan sus propias instancias (val refugio1 = RefugioCentral(), val refugio2 = RefugioCentral()), ocurriría un caos de datos: una parte registraría a "Firulais" en refugio1, pero cuando otra parte intente adoptarlo desde refugio2, el sistema diría que no existe. Tendríamos inventarios desincronizados, mascotas perdidas y adopciones duplicadas. Al usar object, Kotlin garantiza automáticamente que solo haya una instancia en toda la vida de la aplicación, y que todas las partes del programa accedan y modifiquen ese mismo inventario único de forma segura y consistente.
