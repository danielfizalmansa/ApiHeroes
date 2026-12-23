# ApiHeroes – Gestor de personajes con EF Core y PostgreSQL

API REST en **C# / .NET 9** desarrollada en el ciclo de Desarrollo de Aplicaciones Multiplataforma (DAM).

Gestiona los personajes de un juego de rol. Hay cuatro clases (**Guerrero**, **Mago**, **Arquero** y **Clérigo**) y cada una tiene sus propios atributos.

## Tecnologías

- **ASP.NET Core** (controladores)
- **Entity Framework Core** con migraciones
- **PostgreSQL** (Npgsql)

## Modelo de datos

- **Herencia TPT (una tabla por tipo):** la tabla `Personajes` guarda los datos comunes y `Guerreros`, `Magos`, `Arqueros` y `Clerigos` guardan los de cada clase, enlazadas por `Id`.
- **Campo JSONB:** `Rasgos` guarda características libres de cada personaje en formato JSON, y se puede filtrar por ellas.

| Clase | Atributos propios |
|---|---|
| Guerrero | `ArmaPrincipal`, `Furia` |
| Mago | `Mana`, `ElementoPrincipal` |
| Arquero | `Precision`, `TieneMascota` |
| Clérigo | `Deidad`, `PuntosSanacion` |

Atributos comunes: `Nombre` (máx. 50), `Nivel` (1–100), `FechaCreacion`, `Gremio` y `Rasgos`.

## Endpoints

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/heroes` | Lista todos los personajes |
| GET | `/heroes/{id}` | Obtiene un personaje |
| POST | `/heroes` | Crea un personaje (la clase se deduce de los campos enviados) |
| PUT | `/heroes/{id}` | Modifica un personaje |
| DELETE | `/heroes/{id}` | Elimina un personaje |
| GET | `/heroes/filtrar/{rasgo}` | Personajes cuyo JSON de `Rasgos` contiene ese rasgo |
| GET | `/heroes/busqueda` | Magos y clérigos de nivel superior a 50, ordenados por fecha de creación |

Ejemplo de `POST /heroes` (crea un mago porque se envían `mana` y `elementoPrincipal`):

```json
{
  "nombre": "Eldrin",
  "nivel": 60,
  "gremio": "Torre Arcana",
  "rasgos": { "sabio": true, "familiar": "búho" },
  "mana": 500,
  "elementoPrincipal": "Fuego"
}
```

## Cómo ejecutarlo

1. Tener PostgreSQL con una base de datos `heroesdb` (la cadena de conexión está en `GestorHeroes/appsettings.json` y usa el puerto `5433`).
2. Crear las tablas con las migraciones:
   ```
   dotnet ef database update --project GestorHeroes
   ```
   (También está el script `GestorHeroes/ScriptBaseDatos.sql`.)
3. Arrancar la API:
   ```
   dotnet run --project GestorHeroes
   ```

## Autor

**Daniel Fiz Almansa**
[LinkedIn](https://www.linkedin.com/in/daniel-fiz-almansa-431397254/) · [GitHub](https://github.com/danielfizalmansa)
