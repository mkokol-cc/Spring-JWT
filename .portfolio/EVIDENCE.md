# EVIDENCE — Spring-JWT

Evidencia técnica extraída por inspección remota (GitHub API) sin clonado local del repositorio.

## Archivos y artefactos clave
- `pom.xml` — Manifiesto Maven: dependencias y stack backend.
- `src/main/java/com/controlador/LoginController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/controlador/PerfilController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/controlador/RolController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/controlador/UsuarioController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/services/PerfilService.java` — Servicio: lógica de negocio.
- `src/main/java/com/services/RolService.java` — Servicio: lógica de negocio.
- `src/main/java/com/services/UsuarioService.java` — Servicio: lógica de negocio.
- `src/main/java/com/jwt/UserDetailsServiceImpl.java` — Servicio: lógica de negocio, Seguridad/autenticación.
- `src/main/java/com/modelo/Authority.java` — Archivo relevante de implementación/configuración.
- `src/main/java/com/configuracion/WebSecurityConfig.java` — Seguridad/autenticación.
- `src/main/java/com/JwtUsuarioRolesComponentApplication.java` — Seguridad/autenticación.
- `src/main/java/com/jwt/JwtAuthFilter.java` — Seguridad/autenticación.
- `src/main/java/com/jwt/JwtHelper.java` — Seguridad/autenticación.
- `src/main/java/com/modelo/Perfil.java` — Entidad/modelo de persistencia.
- `src/main/java/com/modelo/Rol.java` — Entidad/modelo de persistencia.
- `src/main/java/com/modelo/Usuario.java` — Entidad/modelo de persistencia.
- `src/test/java/com/JwtUsuarioRolesComponentApplicationTests.java` — Seguridad/autenticación.
- `src/main/java/com/configuracion/CustomExceptionHandler.java` — Archivo relevante de implementación/configuración.
- `src/main/java/com/configuracion/GlobalExceptionHandler.java` — Archivo relevante de implementación/configuración.
- `src/main/java/com/DataInitializer.java` — Archivo relevante de implementación/configuración.
- `src/main/java/com/ServletInitializer.java` — Archivo relevante de implementación/configuración.
- `src/main/java/com/repositorio/PerfilRepositorio.java` — Archivo relevante de implementación/configuración.
- `src/main/java/com/repositorio/RolRepositorio.java` — Archivo relevante de implementación/configuración.
- `src/main/java/com/repositorio/UsuarioRepositorio.java` — Archivo relevante de implementación/configuración.

## Endpoints REST detectados (muestra)
- `GET /my-account` -> `getAuthenticatedUser` (src/main/java/com/controlador/LoginController.java)
- `POST /signup` -> `signup` (src/main/java/com/controlador/LoginController.java)
- `POST /login` -> `login` (src/main/java/com/controlador/LoginController.java)
- `POST /my-account` -> `editAuthenticatedUser` (src/main/java/com/controlador/LoginController.java)
- `GET /perfil` -> `listarPerfiles` (src/main/java/com/controlador/PerfilController.java)
- `POST /perfil/save` -> `guardarPerfil` (src/main/java/com/controlador/PerfilController.java)
- `DELETE /perfil/delete` -> `eliminarPerfil` (src/main/java/com/controlador/PerfilController.java)
- `GET /rol` -> `listarRoles` (src/main/java/com/controlador/RolController.java)
- `GET /usuario` -> `listarUsuarios` (src/main/java/com/controlador/UsuarioController.java)
- `POST /usuario/save` -> `guardarUsuario` (src/main/java/com/controlador/UsuarioController.java)
- `DELETE /usuario/delete` -> `eliminarUsuario` (src/main/java/com/controlador/UsuarioController.java)

## Entidades JPA detectadas
- `Perfil` (src/main/java/com/modelo/Perfil.java)
- `Rol` (src/main/java/com/modelo/Rol.java)
- `Usuario` (src/main/java/com/modelo/Usuario.java)

## Señales técnicas (búsqueda en código)
- **Seguridad/JWT:**
  - `pom.xml:12` — `<artifactId>autenticationJWT</artifactId>`
  - `pom.xml:15` — `<name>jwt-usuario-roles-component</name>`
  - `pom.xml:16` — `<description>Componente reutilizable para la autenticacion con JWT</description>`
  - `pom.xml:51` — `<!-- JWT -->`
  - `pom.xml:54` — `<artifactId>jjwt-api</artifactId>`
- **Persistencia/DB:**
  - `src/main/java/com/modelo/Perfil.java:20` — `@Entity`
  - `src/main/java/com/modelo/Rol.java:14` — `@Entity`
  - `src/main/java/com/modelo/Usuario.java:19` — `@Entity`
  - `src/main/java/com/repositorio/PerfilRepositorio.java:3` — `import org.springframework.data.jpa.repository.JpaRepository;`
  - `src/main/java/com/repositorio/PerfilRepositorio.java:9` — `public interface PerfilRepositorio extends JpaRepository<Perfil,Long>{`
- **Testing:**
  - `src/test/java/com/JwtUsuarioRolesComponentApplicationTests.java:9` — `@Test`
- **CI/CD:**
  - `mvnw:227` — `curl $QUIET --user "$MVNW_USERNAME:$MVNW_PASSWORD" -o "$wrapperJarPath" "$wrapperUrl" -f -L || rm -f "$wrapperJarPath"`

## Nota de trazabilidad
Las conclusiones del TECHNICAL_PROFILE se basan en los archivos listados arriba y en la metadata de GitHub (commits, lenguajes, árbol). No se ejecutó el proyecto ni se realizaron pruebas en runtime.
