# README - Correcciones en las clases Usuario, Docente y Curso

## 🔹 Problemas detectados y solucionados

### 1. Clase `Usuario`
- ❌ Uso incorrecto de `@Colun` → debía ser `@Column`.
- ❌ El campo `contraseña` con `ñ` → puede causar problemas, se cambió a `contrasena`.
- ❌ Faltaba `@Entity`.
- ✅ Ahora la relación **Uno a Uno** con `Docente` funciona correctamente con:
  @OneToOne(mappedBy = "usuario")
  @JsonBackReference(value = "docente-usuario")
  private Docente docente;

---

### 2. Clase `Docente`
- ❌ Error tipográfico en la anotación: `@Entit` → debía ser `@Entity`.
- ❌ Faltaba `@Id` en el campo `id`.
- ✅ Se agregó la relación **Uno a Muchos** con `Curso`:
  @OneToMany(mappedBy = "docente", cascade = CascadeType.ALL, orphanRemoval = true)
  @JsonManagedReference(value = "docente-curso")
  private List<Curso> cursos;
- ✅ Se dejó correctamente la relación **Uno a Uno** con `Usuario`:
  @OneToOne
  @JoinColumn(name = "fk_usuario", referencedColumnName = "id_usuario")
  @JsonManagedReference(value = "docente-usuario")
  private Usuario usuario;

---

### 3. Clase `Curso`
- ❌ Uso incorrecto de anotaciones:  
  - `@I` → debía ser `@Id`.  
  - `@Ge` → debía ser `@GeneratedValue`.  
  - `strategy = IDENTITY` → debía ser `GenerationType.IDENTITY`.  
- ❌ Error de sintaxis: un `;` extra en `@JoinColumn`.
- ❌ Faltaba `;` después de `Docente docente`.
- ✅ Se corrigió la relación **Muchos a Uno** con `Docente`:
  @ManyToOne
  @JoinColumn(name = "fk_docente", referencedColumnName = "id")
  @JsonBackReference(value = "docente-curso")
  private Docente docente;

---

## 🔹 Migración de Gradle a Maven
Se realizó una refactorización en la estructura del proyecto, migrando de **Gradle** a **Maven** con el objetivo de garantizar una compatibilidad óptima con **Spring Boot** y sus dependencias.

---

## 🔹 Mejoras adicionales en el modelo
- Se implementaron los métodos *getter* y *setter* en la entidad `Usuario`.
- Se incorporaron las columnas `contrasena` y `telefono` en la tabla `usuarios`.
- Se crearon los enumeradores `TipoUsuario` y `Especialidad`, organizados dentro de la carpeta `ayudas` para mejorar la separación de responsabilidades y la mantenibilidad del código.

---

## 🔹 Relaciones finales entre las clases

- **Usuario ↔ Docente** → Relación **Uno a Uno**.  
- **Docente ↔ Curso** → Relación **Uno a Muchos**.  

### Esquema:
Usuario (1) ---- (1) Docente (1) ---- (*) Curso

---

## 🔹 Manejo de JSON con Jackson
Se utilizaron `@JsonManagedReference` y `@JsonBackReference` para **evitar la recursión infinita** al serializar las relaciones:

- `Docente → Curso` (forward side) usa `@JsonManagedReference`.
- `Curso → Docente` (reverse side) usa `@JsonBackReference`.
- `Docente → Usuario` (forward side) usa `@JsonManagedReference`.
- `Usuario → Docente` (reverse side) usa `@JsonBackReference`.

De esta forma:
- Cuando serializas un **Docente**, verás su **Usuario** y sus **Cursos**.  
- Cuando serializas un **Curso**, no se repite el **Docente** entero.  
- Cuando serializas un **Usuario**, no se repite el **Docente** entero.  

---

## ✅ Estado final
- Código corregido y funcional con **JPA/Hibernate**.  
- Relaciones bien establecidas en base de datos.  
- Serialización segura en **Spring Boot con Jackson**.  
- Proyecto migrado a **Maven** para compatibilidad total con Spring Boot.  
