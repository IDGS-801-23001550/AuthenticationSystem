# Authentication API

Web API de registro y autenticación de usuarios con ASP.NET Core Identity y JWT.

Es el backend de [Auth System App](https://github.com/RichiGM/auth-system-app),
el cliente hecho en Angular.

## Requisitos

- .NET 9 SDK 
- SQL Server (LocalDB o una instancia local)

## Notas de implementación

- **La llave secreta vive fuera del repositorio** (user-secrets). En producción
  iría en variables de entorno o en un vault.
- **CORS** está abierto solo para `http://localhost:4200`, el origen del cliente
  Angular.
- **`MapInboundClaims = false`** en la configuración de JwtBearer conserva los
  claims con su nombre original (`sub`, `email`, `jti`). Sin esto, ASP.NET Core
  traduce `sub` a `ClaimTypes.NameIdentifier` y `User.FindFirst("sub")`
  devolvería null.
- **Reglas de contraseña**: 8 caracteres, mayúscula, minúscula, dígito y símbolo.
  Bloqueo de 15 minutos tras 5 intentos fallidos.
- **Vigencia del token**: 60 minutos, configurable en
  `JwtSettings:ExpirationInMinutes`.
