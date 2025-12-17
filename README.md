# CakePHP tutorial CMS (workspace files)

Estos archivos implementan el tutorial CMS descrito en `Guia_cakephp.txt`.

Archivos añadidos:

- `src/Model/Table/ArticlesTable.php`
- `src/Model/Entity/Article.php`
- `src/Controller/ArticlesController.php`
- `templates/Articles/index.php`
- `templates/Articles/view.php`
- `templates/Articles/add.php`
- `templates/Articles/edit.php`
- `config/app.php` (plantilla mínima, ajustar credenciales)
- `db/schema.sql` (crea tablas y filas de ejemplo)

Siguientes pasos sugeridos:

1. Instalar dependencias de CakePHP con Composer (desde la raíz del proyecto):

```bash
composer create-project --prefer-dist cakephp/app:~4.0 cms
```

O si ya tiene una instalación, asegúrese de colocar estos archivos dentro del esqueleto.

2. Ajustar `config/app_local.php` o `config/app.php` con las credenciales de BD.
3. Importar `db/schema.sql` en su servidor MySQL:

```bash
mysql -u root -p < db/schema.sql
```

4. Ejecutar servidor de desarrollo (desde la raíz del proyecto):

```bash
bin\cake server
```
