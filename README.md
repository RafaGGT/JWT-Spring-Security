# JWT Spring Security

API de ejemplo para autenticación y registro con tokens JWT, Spring Security y persistencia de usuarios. Incluye un controlador de demostración protegido.

## Tecnologías

- Java 17 y Spring Boot 3.4.0.
- Spring Web, Spring Security, Spring Data JPA y Lombok.
- MySQL y Maven Wrapper.

## Configuración y ejecución

Configura una base de datos MySQL mediante las propiedades `spring.datasource.*` de `src/main/resources/application.properties` antes de iniciar la aplicación. Mantén fuera del README y del control de versiones los valores privados de tu entorno.

```bash
./mvnw spring-boot:run
```

Pruebas:

```bash
./mvnw test
```

## Estructura

- `src/main/java/.../auth/`: operaciones de autenticación y DTO de solicitudes/respuestas.
- `src/main/java/.../jwt/`: servicio y filtro JWT.
- `src/main/java/.../config/`: configuración de Spring Security.
- `src/main/java/.../userdto/`: entidad y repositorio de usuarios.
- `src/test/`: pruebas de aplicación.
