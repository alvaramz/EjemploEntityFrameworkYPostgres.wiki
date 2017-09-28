# Ejemplo de Entity Framework con PostgreSQL

## Requisitos

En este proyecto, se han instalado los siguientes paquetes NuGet:

* Npsql.EntityFramework (al instalar este paquete, se instalaron los demás).
* Npsql
* EntityFramework (se está utilizando la versión 6)

## Configuración

Es necesario configurar el Web.config, para agregar el/los DbProviderFactories, y la conexión. A continuación se pone el ejemplo completo, para contextualizar los elementos XML, los relevantes son connectionStrings y DbProviderFactories
```xml
<?xml version="1.0" encoding="utf-8"?>
<!--
  Para obtener más información sobre cómo configurar la aplicación ASP.NET, visite
  https://go.microsoft.com/fwlink/?LinkId=169433
  -->
<configuration>
  <configSections>
    <!-- For more information on Entity Framework configuration, visit http://go.microsoft.com/fwlink/?LinkID=237468 -->
    <section name="entityFramework" type="System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false" />
  </configSections>
  <connectionStrings>
  <add name="psql" connectionString="Host=10.52.12.29;Username=prueba;Password=test;Database=base_prueba" providerName="Npgsql" />
  </connectionStrings>
  <system.data>
    <DbProviderFactories>
      <remove invariant="Npgsql" />
      <add name="Npgsql Data Provider" invariant="Npgsql" description=".Net Data Provider for PostgreSQL" type="Npgsql.NpgsqlFactory, Npgsql, Culture=neutral, PublicKeyToken=5d8b90d52f46fda7" support="FF" />
    </DbProviderFactories>
  </system.data>
  <system.web>
    <compilation debug="true" targetFramework="4.6" />
    <httpRuntime targetFramework="4.6" />
  </system.web>
  <entityFramework>
    <defaultConnectionFactory type="System.Data.Entity.Infrastructure.LocalDbConnectionFactory, EntityFramework">
      <parameters>
        <parameter value="v13.0" />
      </parameters>      
    </defaultConnectionFactory>
    <providers>
      <provider invariantName="System.Data.SqlClient" type="System.Data.Entity.SqlServer.SqlProviderServices, EntityFramework.SqlServer" />
      <provider invariantName="Npgsql" type="Npgsql.NpgsqlServices, Npgsql.EntityFramework" />
    </providers>    
  </entityFramework> 
</configuration>
```

## Ejemplos de Entidades

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using System.Linq;
using System.Web;

/// <summary>
/// Descripción breve de Ejemplo
/// </summary>
[Table("ejemplo", Schema = "public")]
public class Ejemplo
{
    public Ejemplo()
    { }

    [Column("llave_1", Order = 0),Key]
    public int Llave1 { get; set; }

    [Column("llave_2", Order = 1), Key]
    public string Llave2 { get; set; }

    [Column("otra_columna")]
    public string OtraColumna { get; set; }
    
}
```
```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using System.Linq;
using System.Web;

/// <summary>
/// Descripción breve de Parametro
/// </summary>
[Table("parametros", Schema = "public")]
public class Parametro
{
    public Parametro()
    { }


    [Key]
    [Column("nombre")]
    public string Nombre { get; set; }

    [Column("valor")]
    public string Valor { get; set; }
        

    
}
```
## La clase que se encarga de la persistencia de datos:

```csharp
using System;
using System.Collections.Generic;
using System.Data.Entity;
using System.Linq;
using System.Web;

/// <summary>
/// Descripción breve de db_Entities
/// </summary>
public partial class db_Entities : DbContext
{
    
        public db_Entities() : base(nameOrConnectionString: "psql") { }

        public DbSet<Parametro> Parametros { get; set; }

        public DbSet<Ejemplo> Ejemplos { get; set; }

}
```


