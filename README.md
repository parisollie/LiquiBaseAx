# 🗄️ Ejercicios Básicos de Liquibase

Repositorio con ejercicios prácticos de Liquibase realizados en **Mac M5 (Apple Silicon / ARM64)**.

## 📋 Contenido

| Archivo | Descripción |
|---|---|
| `liquibase.properties` | Configuración de conexión a H2 (archivo persistente) |
| `changelog/db.changelog-master.xml` | Changelog maestro con changesets |
| `comandos-liquibase.txt` | Referencia completa de comandos |

---

## ✅ Ejercicio 1: Flujo básico — crear tabla y aplicar changeset

**Objetivo:** dominar el ciclo `updateSQL → update → status → history` con un changeset inicial.

**Comandos practicados:**

~~~bash
liquibase --version                          # Verificar instalación (5.0.5)
liquibase updateSQL                          # Previsualizar SQL sin ejecutar
liquibase update                             # Aplicar changesets pendientes
liquibase status                             # Ver changesets pendientes
liquibase history                            # Ver historial de changesets aplicados
~~~

**Aprendizaje clave:**
- `updateSQL` es un **helper command**: muestra el SQL que se ejecutará, sin modificar la BD
- `update` aplica solo los changesets **no registrados** en `DATABASECHANGELOG`
- La tabla `DATABASECHANGELOG` registra cada changeset con `ID`, `AUTHOR`, `FILENAME`, `MD5SUM`, `ORDEREXECUTED`, `DEPLOYMENT_ID`
- La tabla `DATABASECHANGELOGLOCK` se bloquea/libera alrededor de cada `update` para evitar concurrencia
- **Idempotencia**: un segundo `update` muestra `Run: 0`, `Previously run: 1`

---

## ✅ Ejercicio 2: Agregar un segundo changeset

**Objetivo:** añadir una columna a una tabla existente y verificar que solo se ejecuta el changeset nuevo.

**Changeset agregado:**

~~~xml
<changeSet id="2" author="paulfelix">
    <addColumn tableName="person">
        <column name="email" type="varchar(100)"/>
    </addColumn>
</changeSet>
~~~

**Comandos practicados:**

~~~bash
liquibase updateSQL                          # Ver ALTER TABLE ... ADD email
liquibase update                             # Run: 1, Previously run: 1
liquibase status                             # "is up to date"
liquibase history                            # 2 filas: changeset 1 y 2
~~~

**Aprendizaje clave:**
- Liquibase compara `id:author:filename` contra `DATABASECHANGELOG` y **no re-ejecuta** lo ya aplicado
- Cada `update` genera un **Deployment ID** nuevo (identifica la ejecución, no el changeset)
- El **MD5SUM** del changeset se valida: si modificas un changeset ya aplicado, el `update` falla

---

## ✅ Ejercicio 3: Rollback con `rollbackCount`

**Objetivo:** revertir el último changeset aplicado y observar el efecto en `DATABASECHANGELOG`.

**Comandos practicados:**

~~~bash
liquibase rollbackCountSQL 1                 # Previsualizar rollback
liquibase rollbackCount 1                    # Revertir el último changeset
liquibase status                             # 1 changeset pendiente (::2::paulfelix)
liquibase history                            # Solo changeset 1
~~~

**Aprendizaje clave:**
- `rollbackCount 1` ejecuta el rollback implícito (`DROP COLUMN email`) y **borra la fila** del changeset 2 de `DATABASECHANGELOG`
- `rollbackCountSQL` es el equivalente de `updateSQL` para rollback: previsualiza sin ejecutar
- El changeset revertido vuelve a estar **pendiente** en `status`

---

## ✅ Ejercicio 4: `tag` + `rollback` a un tag

**Objetivo:** marcar un punto de liberación y revertir todo lo posterior a ese tag.

**Comandos practicados:**

~~~bash
liquibase update                             # Re-aplicar changeset 2
liquibase tag v1.0                           # Marcar el último changeset con tag v1.0
# Agregar changeset 3 (addColumn phone)
liquibase updateSQL                          # Ver ALTER TABLE ... ADD phone
liquibase update                             # Run: 1, Previously run: 2
liquibase history                            # 3 filas; tag v1.0 en changeset 2
liquibase rollback v1.0                      # Revertir changeset 3 (posterior al tag)
liquibase status                             # 1 pendiente (::3::paulfelix)
liquibase history                            # 2 filas; tag v1.0 en changeset 2
~~~

**Aprendizaje clave:**
- `tag v1.0` **no ejecuta cambios**: solo escribe `v1.0` en la columna `TAG` del último changeset aplicado
- `rollback v1.0` revierte **todos** los changesets aplicados **después** del tag
- El tag permanece en `history` tras el rollback
- Diferencia clave: `rollbackCount N` revierte los últimos N; `rollback <tag>` revierte todo lo posterior al tag

---

## 🧹 Limpieza y reinicio

~~~bash
rm -rf h2data/                               # Borrar BD H2 persistente
liquibase update                             # Recrear desde cero
~~~

**Nota:** H2 en memoria (`jdbc:h2:mem:testdb`) **no persiste entre invocaciones** de Liquibase, porque cada comando arranca una JVM nueva. Usar `jdbc:h2:file:./h2data/testdb` para persistencia.

---

## ⚠️ Notas importantes (zsh / Mac M5)

- En **zsh interactivo**, el símbolo `#` **no comenta líneas**; pegar bloques con `#` genera errores como `zsh: command not found: #`. Ejecutar comandos **uno por uno** o dentro de un archivo `.sh`
- Liquibase 5.0.5 se instaló vía Homebrew: `/opt/homebrew/Caskroom/liquibase-community/5.0.5`
- Java 17 (Temurin) es requerido; H2 viene incluido en `internal/lib/h2.jar`
- El comando `updateSQL` también acepta la forma `update-sql` en versiones recientes
- Si el changelog queda vacío por un error de pegado, Liquibase lanza `ChangeLogParseException: Unable to parse empty file`

---

## 🚀 Cómo usar este repositorio

~~~bash
git clone https://github.com/parisollie/LiquiBaseAx.git
cd LiquiBaseAx

# Verificar instalación
liquibase --version

# Ejercicio 1: aplicar changeset inicial
liquibase updateSQL
liquibase update
liquibase status
liquibase history

# Ejercicio 3: rollback del último changeset
liquibase rollbackCountSQL 1
liquibase rollbackCount 1

# Limpiar BD y reiniciar
rm -rf h2data/
liquibase update
~~~

---

## 📚 Referencias

- [Documentación oficial de Liquibase](https://docs.liquibase.com/)
- [Comandos de Liquibase](https://docs.liquibase.com/commands/home.html)
- [H2 Database](https://www.h2database.com/)

---

**Autor:** Paul Felix  
**Fecha:** Diciembre 2026
