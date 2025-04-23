# Bienvenido a la Wiki de Programación Avanzada

En esta wiki daremos la presentación sobre el taller propuesto por el docente tutor
La problemática era el aplicar los distintos tipos de relaciones conocidas para poder darle un cambio más dinámico al código propuesto por el docente, con IA GENERATIVA pudimos realizar los cambios en la cardinalidad de las relaciones, en el proyecto ya propuesto, la relaciones era de **uno a muchos** o también conocida como **one to many**, el objetivo era el poder trabajar con los 2 tipos faltantes, como lo son **many to many** y **one to one** además de agregar las tablas necesarias en la base de datos para seguir los lineamientos de la base de datos.

## 📂 Contenidos
- [Objetivo del taller](#objetivo-del-taller)
- [IA utilizada](#ia-utilizada)
- [Prompts o indicaciones](#prompts-o-indicaciones)
- [Cambios hechos](#cambios-hechos)

## Objetivo del taller

El objetivo de dicho taller es poder realizar las preguntas adecuadas a la **IA GENERATIVA** para que así cumplamos con el objetivo propuesto por el docente, además de poder refrescar y mejorar nuestra lógica en datos con las cardinalidad de las relaciones entre entidades de una aplicación ya funcional

## IA utilizada

Para dicho taller realizado, utilizamos la herramienta de ia generativa llamada **GEMINI AI** la cual nos proporcionó las soluciones que cumplían con los requisitos de la tarea  propuesta, esta **IA** es precisa para los problemas que involucran la programación, además que nos da las fuentes de las cuales se pudo sacar la información, etc.
- https://github.com/manfredo7/ParKingZone
- https://github.com/Arabio29/prestaya-api
- https://github.com/dpetrocelli/MusicApp

## Prompts o indicaciones

En este apartado, se mostrará las problemáticas, indicaciones o como también se les dice **prompts** que se utilizaron en la **IA GENERATIVA** para poder realizar la actividad:

```
Hola, Hola, necesito ayuda en algo: Tengo una aplicacion web la cual tengo que editar para poder realizar la actividad de la caputra adjuntada, tengo que realizar esos cambios en el proyecto que te adjuntaré a continuación

```
Se le adjunto la captura del taller propuesto y las clases dentro del proyecto para que tenga la visión correcta de la estructura de nuestro proyecto

```
Estas son las clases que estan en el proyecto, como la relación one to many ya está en dicho proyecto no es necesario trabajarla de nuevo, lo que necesito es lo de la relacion one to one y many to many en la clase de CITA ya que ahí se conectan todas las entidads para poder realizar la cita correspodiente

```
Aquí explico a detalle lo que se requería en el proyecto propuesto
Estas 2 directrices fueron suficientes para poder realizar el proyecto, ya que la implementación del código propuesto por la **IA** fue correcto, se crearon 2 clases más las cuales fueron ```Pago``` y la clase ```Promocion``` para poder hacer las relaciones correspondientes

## Cambios hechos
```java
import jakarta.persistence.*;

import java.util.List;

import java.time.LocalDateTime;

@Entity
@Table(name="cita")
public class Cita {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    @Column(name = "fecha_hora")
    private LocalDateTime fechaHora;
    @ManyToOne
    @JoinColumn(name = "cliente_id")
    private Cliente cliente;
    @ManyToOne
    @JoinColumn(name = "barbero_id")
    private Barbero barbero;
    @ManyToOne
    @JoinColumn(name = "servicio_id")
    private Servicio servicio;
    private String estado;
    private String notas;

    //Relacion UNO A UNO (ONE TO ONE)

    @OneToOne(cascade = CascadeType.ALL)
    @JoinColumn(name = "pago_id")
    private Pago pago;

    //Relacion MUCHOS A MUCHOS (MANY TO MANY)

    @ManyToMany(cascade = {CascadeType.PERSIST, CascadeType.MERGE})
    @JoinTable(
            name = "cita_promocion",
            joinColumns = @JoinColumn(name = "cita_id"),
            inverseJoinColumns = @JoinColumn(name = "promocion_id")
    )
    private List<Promocion> promociones;

```

Aquí podemos observar como se pudo aumentar con éxito los apartados de las relaciones que necesitábamos en la clase  ```CITA``` al igual que las 2 clases que se crearon para poder realizar las conexiones

**-CLASE PAGO**
```java
@Entity
@Table(name = "pago")
public class Pago {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private double monto;
    private LocalDateTime fechaPago;
    private String metodoPago;

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public double getMonto() {
        return monto;
    }

    public void setMonto(double monto) {
        this.monto = monto;
    }

    public LocalDateTime getFechaPago() {
        return fechaPago;
    }

    public void setFechaPago(LocalDateTime fechaPago) {
        this.fechaPago = fechaPago;
    }

    public String getMetodoPago() {
        return metodoPago;
    }

    public void setMetodoPago(String metodoPago) {
        this.metodoPago = metodoPago;
    }
}
```
**-CLASE PROMOCIÓN**
```java
package ec.edu.utpl.carreras.computacion.barberiaweb.model;

import jakarta.persistence.*;
import java.util.List;

@Entity
@Table(name = "promocion")
public class Promocion {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String nombre;
    private String descripcion;
    private double descuento;

    @ManyToMany(mappedBy = "promociones")
    private List<Cita> citas;
    

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getNombre() {
        return nombre;
    }

    public void setNombre(String nombre) {
        this.nombre = nombre;
    }

    public String getDescripcion() {
        return descripcion;
    }

    public void setDescripcion(String descripcion) {
        this.descripcion = descripcion;
    }

    public double getDescuento() {
        return descuento;
    }

    public void setDescuento(double descuento) {
        this.descuento = descuento;
    }

    public List<Cita> getCitas() {
        return citas;
    }

    public void setCitas(List<Cita> citas) {
        this.citas = citas;
    }
}

```














