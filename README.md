<p align="center">
  <img src="assets/titulo.svg" width="800" alt="Hola, soy Jorge Martín Pérez Moreno 👋 — Desarrollador Software Junior">
</p>

<p align="center">📍 Madrid, España · <b>Disponible para prácticas y empleo, incorporación inmediata</b> (presencial, híbrido o remoto)</p>

<p align="center">
  <a href="https://www.linkedin.com/in/jorge-martin-perez-moreno"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat" alt="LinkedIn"></a>
  <a href="https://jorge-martin-dev.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-000000?style=flat&logo=netlify&logoColor=white" alt="Portfolio"></a>
  <a href="mailto:jorgemartinpm@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white" alt="Email"></a>
</p>

<p align="center"><img src="assets/separador.svg" width="100%" height="6" alt=""></p>

## 🙋 Sobre mí

Vengo de **más de 9 años en banca y servicios financieros** (CaixaBank, Liberbank, Eurocaja Rural y DCredit), donde gestioné carteras de clientes, expedientes hipotecarios e incidencias operativas con plazos de resolución inferiores a 24 h.

En 2025 di el salto al desarrollo de software. Desde entonces me formo en **backend con Java y Spring** en programas de Accenture y la Universidad San Pablo CEU, y en **Cloud y DevOps** con AWS, Docker, Kubernetes y Terraform.

Mi experiencia en banca me aporta algo que valoran los equipos técnicos: **entiendo el negocio financiero desde dentro**, trabajo con SLA y priorizo por impacto.

<p align="center"><img src="assets/separador.svg" width="100%" height="6" alt=""></p>

## 🛠️ Stack técnico

### Backend

<img src="assets/stack-backend.svg" alt="Java SE, Java EE, Spring Boot, Spring MVC, Spring Data, Spring Security, Hibernate, Maven, Apache Tomcat, Python">

### Bases de datos

<img src="assets/stack-bbdd.svg" alt="SQL, MySQL">

### Calidad y testing

<img src="assets/stack-calidad.svg" alt="SonarQube, Postman">

### DevOps y herramientas

<img src="assets/stack-devops.svg" alt="Docker, Git, GitHub, GitHub Copilot, IntelliJ IDEA, Visual Studio Code">

### En formación · Bootcamp Cloud y DevOps

<img src="assets/stack-cloud.svg" alt="AWS, Kubernetes, Terraform">

<p align="center"><img src="assets/separador.svg" width="100%" height="6" alt=""></p>

## 🚀 Proyectos destacados

### 📚 [Library Management API](https://github.com/JorgeMPM/library-management-api) · *proyecto final*
API REST para gestionar los libros, autores, categorías y préstamos de una biblioteca.
- **Problema y solución:** una biblioteca necesita saber qué ejemplares hay disponibles y quién tiene cada uno. La API gestiona el catálogo y los préstamos: al prestar un libro se descuenta su stock y al devolverlo se repone, siempre de forma atómica, y los préstamos vencidos se detectan al consultarlos.
- **Implementación técnica:** arquitectura por capas con DTOs (`record`) y mappers. Spring Data JPA con una consulta JPQL de filtros opcionales, paginación y ordenación. Validaciones personalizadas, manejo global de errores con una respuesta común y seguridad stateless con JWT y dos roles. 12 tests con JUnit 5, Mockito y MockMvc, e imagen Docker multi-stage.
- **Stack:** Java 21 · Spring Boot 4 · Spring Data JPA · Spring Security · JWT · MySQL 8 · Swagger · JUnit 5 · Mockito · Docker

### ✅ [Task Manager API](https://github.com/JorgeMPM/task-manager-api) · *proyecto incremental*
API REST de gestión de tareas con categorías y etiquetas.
- **Problema y solución:** organizar tareas por estado, prioridad, categoría y etiquetas, y poder consultarlas con filtros. Se construyó en 12 entregas, cada una sobre la anterior: de un controller básico a una API con persistencia, validación, seguridad, tests y Docker.
- **Implementación técnica:** relaciones `@ManyToOne` y `@ManyToMany`, consultas paginadas por categoría, etiqueta, estado y prioridad, y una validación propia: las tareas de prioridad alta exigen fecha límite. 35 tests (unitarios, `@WebMvcTest`, `@DataJpaTest` e integración) con cobertura medida con JaCoCo.
- **Stack:** Java 17 · Spring Boot 4 · Spring Data JPA · Spring Security · JWT · MySQL 8 · H2 · Swagger · JUnit 5 · Mockito · JaCoCo · Docker

### 🏦 [Análisis del riesgo de impago](https://github.com/JorgeMPM/analisis-banco-berka) · *análisis de datos*
Análisis con SQL de los datos reales y anónimos de un banco checo: 8 tablas y más de un millón de filas.
- **Problema y solución:** un banco necesita saber qué préstamos tienen más riesgo antes de concederlos. Respondo a 7 preguntas de negocio y termino con recomendaciones. Entre los hallazgos: con cuota alta falla 1 de cada 5 préstamos, y los 27 clientes que habían estado en números rojos antes del préstamo acabaron con impago.
- **Implementación técnica:** comprobación previa de la calidad de los datos, tabla de códigos propia con restricciones `CHECK`, consultas con `JOIN` de hasta 4 tablas, CTE, agregación condicional y `ROLLUP`, y un procedimiento almacenado que devuelve la ficha de una cuenta.
- **Stack:** SQL · MySQL 8 · Visual Studio Code · Git

### 🏨 [Aplicación de Gestión Hotelera](https://github.com/JorgeMPM/ProyectoHotelAppEquipo) · *proyecto en equipo*
Aplicación web para la gestión integral de un hotel: habitaciones, huéspedes, reservas e incidencias.
- **Problema y solución:** la operativa diaria de un hotel requiere que cada perfil acceda solo a lo que le corresponde. La aplicación centraliza la gestión en un único sistema con autenticación y control de acceso por rol (recepcionista y supervisor).
- **Implementación técnica:** arquitectura en capas (controller · service · DAO) con interfaces y configuración de Spring basada en clases Java. Persistencia con Hibernate (`SessionFactory`) y transacciones declarativas con `@Transactional`. Excepciones personalizadas por operación y código documentado con Javadoc.
- **Stack:** Java 11 · Spring MVC 5 · Hibernate 5 · MySQL 8 · JSP · JSTL · Maven · Apache Tomcat · Git

### 📻 [Gestión de Eventos para Emisora de Radio](https://github.com/JorgeMPM/GestionEventosEmisoraRadio_JavaEE)
Aplicación web para consultar los eventos musicales de una emisora de radio.
- **Problema y solución:** el equipo de la emisora necesita localizar eventos de forma rápida y con acceso restringido. La aplicación ofrece inicio y cierre de sesión, listado de eventos y búsqueda por criterio.
- **Implementación técnica:** patrón MVC con Front Controller: un único servlet recibe todas las peticiones y las delega en controladores que implementan una interfaz común. Acceso a datos con JDBC mediante un pool de conexiones (`DataSource`) y consultas parametrizadas con `PreparedStatement`. Gestión centralizada de errores con una excepción propia.
- **Stack:** Java 11 · Java EE (Servlets · JSP · JSTL) · JDBC · MySQL 8 · Apache Tomcat · Git

<p align="center"><img src="assets/separador.svg" width="100%" height="6" alt=""></p>

## 🎓 Certificaciones

| Certificación | Emisor | Fecha |
|---|---|---|
| IT Specialist – Java | Certiport (Pearson VUE) | Dic. 2026 |
| IT Specialist – Software Development | Certiport (Pearson VUE) | Dic. 2026 |
| IT Specialist – Databases | Certiport (Pearson VUE) | Dic. 2026 |
| Oracle Cloud Infrastructure 2025 Certified Foundations Associate | Oracle University | Abr. 2026 |
| Critical Career Skills – Generative AI Foundations | Certiport (Pearson VUE) | Feb. 2026 |
| PCEP-30-02 – Certified Entry-Level Python Programmer | Python Institute | Jun. 2025 |

<p align="center"><img src="assets/separador.svg" width="100%" height="6" alt=""></p>

## 📚 Formación técnica

- **Programa de Especialización en Desarrollo Backend Java e IA Generativa** · Accenture y Universidad San Pablo CEU · 2026
- **Bootcamp Cloud Computing y DevOps** · BlockStellart · 2025 – actualidad
- **Programa de Especialización en Desarrollo Backend Java** · Accenture · 2025 – 2026

<p align="center"><img src="assets/separador.svg" width="100%" height="6" alt=""></p>

## 🌍 Idiomas

Español (nativo) · Inglés B1 (experiencia profesional en Reino Unido)

<p align="center"><img src="assets/separador.svg" width="100%" height="6" alt=""></p>

## 📫 Contacto

<p align="center">
  <img src="assets/contacto.svg" width="700" alt="Construyamos algo que llegue a producción">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/jorge-martin-perez-moreno"><img src="https://img.shields.io/badge/LinkedIn-jorge--martin--perez--moreno-0A66C2?style=for-the-badge&labelColor=555555" alt="LinkedIn: jorge-martin-perez-moreno"></a>
  <a href="https://jorge-martin-dev.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-jorge--martin--dev-000000?style=for-the-badge&logo=netlify&logoColor=white&labelColor=555555" alt="Portfolio: jorge-martin-dev"></a>
  <a href="mailto:jorgemartinpm@gmail.com"><img src="https://img.shields.io/badge/Email-jorgemartinpm%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white&labelColor=555555" alt="Email: jorgemartinpm@gmail.com"></a>
</p>

<img src="assets/ola.svg" width="100%" alt="">
