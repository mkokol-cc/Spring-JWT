# TECHNICAL PROFILE — Spring-JWT

## 1. Identificación del proyecto
- **Nombre:** Spring-JWT
- **URL:** https://github.com/mkokol-cc/Spring-JWT
- **Visibilidad:** PUBLIC
- **Tipo:** backend
- **Estado (evaluado):** inactivo
- **Es demo:** No determinable / No evidente
- **Fecha de creación:** 2024-04-11
- **Última actualización (repo):** 2024-04-11
- **Último push:** 2024-04-11
- **Rama por defecto:** master
- **Cantidad de ramas (observadas por API):** 1
- **Commits (muestra):** 2 commits recientes recuperados (límite API); total histórico no determinable sin paginación completa.
- **Último commit (mensaje):** first commit
- **Lenguaje principal:** Java
- **Lenguajes (bytes):** Java (40221 bytes)
- **Tamaño repo:** 76 KB (metadato GitHub)
- **Completitud de inspección:** alta (cobertura amplia de archivos clave)

## 2. Resumen ejecutivo técnico
Spring-JWT es un proyecto clasificado como backend en el dominio autenticación/seguridad, con estado inactivo según última actividad (2024-04-11). La evidencia inspeccionada muestra un stack centrado en Spring Boot (Maven), Spring Data JPA, Spring Security, Spring Web y una orientación técnica backend orientada a servicios. El valor profesional principal está en Backend Developer, Java Developer, QA Automation (básico), con potencial de portfolio 8/10 y complejidad técnica estimada 6/10 (confianza 8/10).

## 3. Objetivo y problema que resuelve
- **Descripción declarada:** Implementation of JWT with Spring Boot 3.2.4 and Spring Framework 6.1.5
- **Objetivo técnico inferido:** Implementation of JWT with Spring Boot 3.2.4 and Spring Framework 6.1.5
- **Problema de negocio/dominio:** autenticación/seguridad (inferido a partir de nombre, estructura y código; no hay evidencia de requerimientos formales en el repo).
- **Evidencia:** `pom.xml, src/main/java/com/controlador/LoginController.java, src/main/java/com/controlador/PerfilController.java`.

## 4. Descripción funcional
- **Tipo de aplicación:** backend.
- **Dominio:** autenticación/seguridad.
- **Usuarios previstos (inferidos):** 
- No determinable con evidencia estática suficiente.
- **Módulos/áreas funcionales detectadas:** 
- Backend - controladores: `LoginController.java`, `PerfilController.java`, `RolController.java`, `UsuarioController.java`
- Servicios/lógica: `PerfilService.java`, `RolService.java`, `UsuarioService.java`
- Modelo de datos: `Perfil`, `Rol`, `Usuario`

## 5. Funcionalidades principales
### Implementadas / verificables en código
- Exposición de endpoints REST (evidencia: 11 mapeos detectados)
- Capa de controladores backend (4 archivos)
- Capa/servicios de lógica de negocio (3 archivos detectados)
- Modelado de entidades persistentes (3 entidades detectadas)
- Mecanismos de autenticación/autorización (indicios en código/config)
- Presencia de pruebas automatizadas (1 archivos de test/spec)
- Manejo de archivos/uploads (indicio)

### Parcialmente implementadas / con evidencia incompleta
- Pipeline CI/CD no evidenciado.
- Documentación formal de API (OpenAPI/Swagger) no evidenciada.

### Planificadas / no implementadas / no determinables
- No determinado / no evidenciado en la inspección.

## 6. Arquitectura del software
- **Estilo observado:** Capa de controladores (Spring MVC/REST), Capa de repositorios (Spring Data), Capa de servicios, Configuración de seguridad Spring Security, Modelo de entidades JPA.
- **Patrones/capas detectadas:** Capa de controladores (Spring MVC/REST), Capa de repositorios (Spring Data), Capa de servicios, Configuración de seguridad Spring Security, Modelo de entidades JPA.
- **Separación de responsabilidades:** Presente (capas controller/service/repository/component detectadas).
- **Estructura de directorios (muestra):** `.gitignore, .mvn/wrapper/maven-wrapper.jar, .mvn/wrapper/maven-wrapper.properties, mvnw, mvnw.cmd, pom.xml, src/main/java/com/DataInitializer.java, src/main/java/com/JwtUsuarioRolesComponentApplication.java, src/main/java/com/ServletInitializer.java, src/main/java/com/configuracion/CustomExceptionHandler.java, src/main/java/com/configuracion/GlobalExceptionHandler.java, src/main/java/com/configuracion/WebSecurityConfig.java...`
- **Indicadores de componentes principales:** controladores=4, servicios=3, repositorios=0, entidades=3, componentes Angular=0.

## 7. Stack tecnológico
- **Lenguajes:** Java (40221 bytes)
- **Frameworks:** Spring Boot (Maven), Spring Data JPA, Spring Security, Spring Web
- **Librerías:** Bean Validation (Jakarta Validation), JJWT
- **Bases de datos:** H2, PostgreSQL
- **Infraestructura:** No evidenciada
- **Testing:** Pruebas Java (src/test)
- **Integraciones:** No evidenciadas

## 8. Implementación del backend
- **Presencia:** Sí
- **Controladores:** 4 (`LoginController.java, PerfilController.java, RolController.java, UsuarioController.java`)
- **Servicios:** 3 Java / 0 TS
- **Repositorios:** 0
- **Endpoints detectados (muestra):**
| Método | Ruta | Handler | Archivo |
|---|---|---|---|
| GET | `/my-account` | `getAuthenticatedUser` | `src/main/java/com/controlador/LoginController.java` |
| POST | `/signup` | `signup` | `src/main/java/com/controlador/LoginController.java` |
| POST | `/login` | `login` | `src/main/java/com/controlador/LoginController.java` |
| POST | `/my-account` | `editAuthenticatedUser` | `src/main/java/com/controlador/LoginController.java` |
| GET | `/perfil` | `listarPerfiles` | `src/main/java/com/controlador/PerfilController.java` |
| POST | `/perfil/save` | `guardarPerfil` | `src/main/java/com/controlador/PerfilController.java` |
| DELETE | `/perfil/delete` | `eliminarPerfil` | `src/main/java/com/controlador/PerfilController.java` |
| GET | `/rol` | `listarRoles` | `src/main/java/com/controlador/RolController.java` |
| GET | `/usuario` | `listarUsuarios` | `src/main/java/com/controlador/UsuarioController.java` |
| POST | `/usuario/save` | `guardarUsuario` | `src/main/java/com/controlador/UsuarioController.java` |
| DELETE | `/usuario/delete` | `eliminarUsuario` | `src/main/java/com/controlador/UsuarioController.java` |
- **Validaciones / manejo de errores:** Indicios de validación (@Valid/Validator/constraints) detectados.
- **Observación:** Lógica de negocio concentrada en capa service (patrón habitual Spring) — verificar por evidencia de archivos.

## 9. Implementación del frontend
- **Presencia:** No evidenciada / no aplica
- **Componentes Angular:** 0
- **Rutas detectadas (muestra):** 
- No determinado / no evidenciado en la inspección.
- **Servicios frontend:** 0
- **Gestión de estado:** No aplica / no evidenciado
- **Formularios/validaciones:** No evidenciado.
- **Comunicación con API:** No evidenciado.

## 10. Diseño y persistencia de datos
- Entidades JPA detectadas: 3 (ver sección de modelo).
- Motores/tecnologías declaradas: H2, PostgreSQL.
- Configuración de datasource en properties/yml (indicio).
- Relaciones JPA declaradas (@OneToMany/@ManyToOne/etc.).
- **Entidades (muestra):**
- - `Perfil` (`src/main/java/com/modelo/Perfil.java`)
- - `Rol` (`src/main/java/com/modelo/Rol.java`)
- - `Usuario` (`src/main/java/com/modelo/Usuario.java`)

## 11. APIs e integraciones
- **APIs expuestas:** Sí, REST (según endpoints detectados)
- **Integraciones externas:** No evidenciadas
- **Comunicación interna:** No determinable / no aplica

## 12. Seguridad
- Configuración Spring Security detectada.
- Manejo de JWT/filtro de autenticación detectado en código.
- Uso de PasswordEncoder/BCrypt para hash de contraseñas (indicio).
- Reglas de autorización por roles/authorities (indicio).

## 13. Infraestructura y DevOps
- No se detectaron artefactos DevOps/CI-CD en el árbol inspeccionado.
- **Variables de entorno / configuración:** application.properties/yml o .env.example detectados (indicio)

## 14. Testing y calidad
- Archivos de prueba detectados: 1.
- Herramienta/indicio: Pruebas Java (src/test).
- **Lint/format (observable):** No evidenciado.
- **Calidad estructural:** separación por capas/componentes observable.

## 15. Competencias técnicas demostradas
| Competencia | Evidencia de implementación | Tecnologías | Evidencia (archivos) | Profundidad |
|---|---|---|---|---|
| Diseño/implementación de API backend | Controladores/handlers REST detectados (4 controladores, 11 mapeos). | Spring Web/REST, Java | `src/main/java/com/controlador/LoginController.java; src/main/java/com/controlador/PerfilController.java; src/main/java/com/controlador/RolController.java` | Intermedia |
| Encapsulación de lógica de negocio | Capa de servicios separada (3 servicios). | Spring Service / servicios TS | `src/main/java/com/services/PerfilService.java; src/main/java/com/services/RolService.java; src/main/java/com/services/UsuarioService.java` | Básica |
| Persistencia y modelado de datos | Entidades JPA: 3; repositorios: 0. | Spring Data JPA, Java | `src/main/java/com/modelo/Perfil.java; src/main/java/com/modelo/Rol.java` | Intermedia |
| Seguridad y control de acceso | Indicios de JWT/guards/interceptores/config de seguridad en código. | Spring Security/JWT/Angular guards | `pom.xml; pom.xml; pom.xml` | Intermedia |
| Testing automatizado (evidencia parcial) | 1 archivos de prueba/spec detectados. | Pruebas Java (src/test) | `src/test/java/com/JwtUsuarioRolesComponentApplicationTests.java` | Básica |


## 16. Estado actual del proyecto
- **Estado:** inactivo
- **Última actividad:** 2024-04-11
- **Mantenibilidad (observada):** media
- **Documentación existente:** README mínimo/ausente
- **Facilidad de instalación (estimada):** media si hay manifests (pom/package/docker) (no ejecutado).

## 17. Limitaciones y deuda técnica
- README ausente o mínimo: reduce contexto funcional declarativo.
- No se observó configuración de CI/CD en los archivos inspeccionados.
- Deuda técnica adicional: Sin CI/CD observable; reproducibilidad de despliegue depende de configuración manual.
- Deuda técnica adicional: Dependencias SNAPSHOT o configuración inestable (indicio en pom.xml).

## 18. Evaluación de valor profesional
- Complejidad técnica: **6/10** — basada en cantidad de módulos, stack, endpoints/entidades/componentes e integraciones detectadas.
- Profundidad de implementación: **7/10** — basada en capas presentes, volumen de artefactos y señales de seguridad/testing.
- Calidad técnica observable: **6/10** — basada en estructura, configuración, tests/CI y validaciones visibles (inspección estática).
- Relevancia profesional: **7/10** — alineación con prácticas demandadas (APIs, SPA, persistencia, integraciones).
- Potencial de portfolio: **8/10** — valor demostrativo para procesos de selección.
- Calidad documental observable: **4/10** — README/manifests/docs detectados (no incluye este informe generado).
- **Justificación global:** Evaluación conservadora basada en evidencia estática inspeccionada remotamente; no se ejecutó build ni tests.

## 19. Perfiles laborales relacionados
- Backend Developer
- Java Developer
- QA Automation (básico)

## 20. Conclusiones técnicas
Spring-JWT es un proyecto clasificado como backend en el dominio autenticación/seguridad, con estado inactivo según última actividad (2024-04-11). La evidencia inspeccionada muestra un stack centrado en Spring Boot (Maven), Spring Data JPA, Spring Security, Spring Web y una orientación técnica backend orientada a servicios. El valor profesional principal está en Backend Developer, Java Developer, QA Automation (básico), con potencial de portfolio 8/10 y complejidad técnica estimada 6/10 (confianza 8/10).
- **Recomendación para portfolio:** Priorizar en portfolio técnico por evidencia de implementación completa relativa.
