---
title: 4. Herencia + Introducción a SOLID (S y O)
description: "Explicación de la herencia en Java y los principios SOLID (S y O)"
---


---

### 1. Herencia (Inheritance)

#### Explicación detallada

La **herencia** es uno de los pilares fundamentales de la Programación Orientada a Objetos.  
Permite que una clase (llamada **subclase** o **clase hija**) herede atributos y métodos de otra clase (llamada **superclase** o **clase padre**).

**Palabra clave en Java:** `extends`

```java
public class Hijo extends Padre {
    // ...
}
```

#### Conceptos importantes

| Concepto              | Descripción |
|-----------------------|-----------|
| **Superclase**        | Clase de la que se hereda |
| **Subclase**          | Clase que hereda |
| **`super`**           | Palabra clave para llamar al constructor o métodos de la clase padre |
| **Sobreescritura**    | Redefinir un método de la clase padre (`@Override`) |
| **Herencia simple**   | Java solo permite heredar de **una** clase (no hay herencia múltiple de clases) |

#### ¿Qué se hereda?
- Atributos y métodos `public` y `protected`
- Atributos y métodos con visibilidad de paquete (si están en el mismo paquete)
- **No** se heredan los constructores ni los miembros `private` (aunque se pueden acceder mediante getters/setters públicos)

#### Ventajas de la herencia
- Reutilización de código
- Facilita el polimorfismo
- Permite crear jerarquías lógicas (ej: Animal → Perro, Gato)

#### Ejemplo básico de herencia

```java
// Superclase
public class Animal {
    protected String nombre;

    public Animal(String nombre) {
        this.nombre = nombre;
    }

    public void comer() {
        System.out.println(nombre + " está comiendo.");
    }

    public void dormir() {
        System.out.println(nombre + " está durmiendo.");
    }
}

// Subclase
public class Perro extends Animal {
    private String raza;

    public Perro(String nombre, String raza) {
        super(nombre);          // Llamada al constructor del padre
        this.raza = raza;
    }

    // Sobreescritura de método
    @Override
    public void comer() {
        System.out.println(nombre + " (perro de raza " + raza + ") está comiendo croquetas.");
    }

    public void ladrar() {
        System.out.println(nombre + " está ladrando: ¡Guau guau!");
    }
}
```

**Uso:**
```java
Perro miPerro = new Perro("Max", "Labrador");
miPerro.comer();    // Usa la versión sobreescrita
miPerro.dormir();   // Heredado
miPerro.ladrar();   // Propio de Perro
```

---

### 2. Recopilación de ejercicios de Herencia

#### Ejercicio 1 – Jerarquía básica de Figuras
Crea una superclase `Figura` con:
- Atributo `color`
- Método `calcularArea()` (puede devolver 0 por defecto)
- Método `mostrarInfo()`

Crea dos subclases:
- `Circulo` (radio)
- `Rectangulo` (base y altura)

Ambas deben sobreescribir `calcularArea()`.

#### Ejercicio 2 – Empleados
Crea la clase `Empleado` con:
- nombre, salarioBase
- método `calcularSalario()` (devuelve salarioBase)

Crea dos subclases:
- `EmpleadoTiempoCompleto` → recibe un bono fijo
- `EmpleadoPorHoras` → recibe horas trabajadas y valor por hora

Ambas deben sobreescribir `calcularSalario()`.

#### Ejercicio 3 – Vehículos
Crea la clase `Vehiculo` con:
- marca, modelo, año
- método `acelerar()`
- método `frenar()`

Crea subclases:
- `Coche` (número de puertas)
- `Moto` (tiene o no sidecar)
- `Camion` (capacidad de carga en toneladas)

Agrega un método específico a cada subclase y sobreescribe `acelerar()` en al menos dos de ellas.

#### Ejercicio 4 – Sistema de Cuentas Bancarias
Crea `CuentaBancaria` (número de cuenta, saldo, titular).  
Métodos: `depositar()`, `retirar()`, `consultarSaldo()`.

Crea subclases:
- `CuentaAhorros` → genera intereses
- `CuentaCorriente` → permite sobregiro hasta cierto límite

#### Ejercicio 5 – Jerarquía de Personas (más completo)
```
Persona
 ├── Estudiante
 └── Profesor
      └── ProfesorTiempoCompleto
```

Implementa atributos y métodos coherentes en cada nivel.

---

### 3. Principios SOLID (solo S y O por ahora)

**SOLID** es un conjunto de 5 principios de diseño orientado a objetos que ayudan a escribir código más mantenible, flexible y escalable.

Por ahora solo veremos los dos primeros:

---

#### S – Single Responsibility Principle (Principio de Responsabilidad Única)

**Definición:**  
Una clase debe tener **una sola razón para cambiar**.  
Es decir, una clase debe encargarse de **una sola responsabilidad**.

**Mal ejemplo (viola S):**
```java
public class Usuario {
    private String nombre;
    private String email;

    public void guardarEnBaseDeDatos() { ... }
    public void enviarEmailBienvenida() { ... }
    public void generarReporte() { ... }
}
```
Esta clase tiene demasiadas responsabilidades: datos del usuario + persistencia + envío de emails + reportes.

**Buen ejemplo (cumple S):**
```java
public class Usuario {
    private String nombre;
    private String email;
    // Solo datos y comportamiento del usuario
}

public class UsuarioRepository {
    public void guardar(Usuario usuario) { ... }
}

public class EmailService {
    public void enviarBienvenida(Usuario usuario) { ... }
}
```

---

#### O – Open/Closed Principle (Principio Abierto/Cerrado)

**Definición:**  
Las entidades de software (clases, módulos, funciones) deben estar **abiertas para extensión** pero **cerradas para modificación**.

Es decir:  
Debemos poder agregar nuevo comportamiento **sin modificar** el código existente.

**Mal ejemplo (viola O):**
```java
public class CalculadoraArea {
    public double calcular(Object figura) {
        if (figura instanceof Circulo) {
            // ...
        } else if (figura instanceof Rectangulo) {
            // ...
        }
        // Cada vez que agregue una nueva figura, tengo que modificar esta clase
    }
}
```

**Buen ejemplo (cumple O):**
```java
public abstract class Figura {
    public abstract double calcularArea();
}

public class Circulo extends Figura {
    public double calcularArea() { ... }
}

public class Rectangulo extends Figura {
    public double calcularArea() { ... }
}

// Puedo agregar nuevas figuras sin tocar el código existente
public class CalculadoraArea {
    public double calcular(Figura figura) {
        return figura.calcularArea();
    }
}
```

---

### 4. Ejemplos de S y O juntos

**Ejemplo completo que aplica S y O:**

```java
// S: Cada clase tiene una sola responsabilidad
// O: Abierto a extensión (nuevos tipos de descuento), cerrado a modificación

public interface Descuento {
    double aplicar(double precio);
}

public class SinDescuento implements Descuento {
    public double aplicar(double precio) {
        return precio;
    }
}

public class DescuentoPorcentaje implements Descuento {
    private double porcentaje;

    public DescuentoPorcentaje(double porcentaje) {
        this.porcentaje = porcentaje;
    }

    public double aplicar(double precio) {
        return precio * (1 - porcentaje / 100);
    }
}

public class DescuentoFijo implements Descuento {
    private double cantidad;

    public DescuentoFijo(double cantidad) {
        this.cantidad = cantidad;
    }

    public double aplicar(double precio) {
        return Math.max(0, precio - cantidad);
    }
}

public class Producto {
    private String nombre;
    private double precio;
    private Descuento descuento;   // Inyección de dependencia

    public Producto(String nombre, double precio, Descuento descuento) {
        this.nombre = nombre;
        this.precio = precio;
        this.descuento = descuento;
    }

    public double getPrecioFinal() {
        return descuento.aplicar(precio);
    }
}
```

---

### 5. Recopilación de ejercicios para aplicar S y O

#### Ejercicio A – Aplicar Single Responsibility
Toma la siguiente clase (que viola S) y sepárala en varias clases con una sola responsabilidad:

```java
public class Factura {
    private String cliente;
    private List<String> items;
    private double total;

    public void agregarItem(String item) { ... }
    public void calcularTotal() { ... }
    public void guardarEnBaseDeDatos() { ... }
    public void imprimirFactura() { ... }
    public void enviarPorEmail() { ... }
}
```

#### Ejercicio B – Aplicar Open/Closed
Crea un sistema de notificaciones que pueda enviar mensajes por:
- Email
- SMS
- Push Notification

El sistema debe permitir agregar nuevos tipos de notificación **sin modificar** la clase principal que envía las notificaciones.

#### Ejercicio C – Combinar Herencia + S + O
Diseña un sistema de cálculo de salarios usando herencia y los principios S y O:

- Diferentes tipos de empleados (tiempo completo, por horas, freelance)
- Diferentes formas de cálculo de bonos
- Que sea fácil agregar un nuevo tipo de empleado o un nuevo tipo de bono sin modificar código existente.

#### Ejercicio D – Refactorización
Se te da un código que viola S y O. Debes refactorizarlo aplicando ambos principios.

---

### Resumen de lo visto

| Tema              | Idea clave |
|-------------------|----------|
| **Herencia**      | Reutilizar código mediante jerarquías (`extends`) |
| **S (SRP)**       | Una clase = una responsabilidad |
| **O (OCP)**       | Abierto a extensión, cerrado a modificación |

---