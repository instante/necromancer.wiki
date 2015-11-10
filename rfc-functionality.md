# RFC: Necromancer functionality

instante/necromancer should be an (web-)UI utility to maintain projects built on Instante - provide UI for package management systems (bower, composer), database management - configuration, migrations etc., project configuration, instante plugins installation etc.

## Proposed non-functional requirements:

instante/necromancer should be installed as a composer dependency to each project built on Instante individually for several reasons:
1. compatibility: allows you to maintain projects on older alongside with newer Instante versions
2. simplicity: there is no need to "manage all projects at once", therefore the tool would be unnecessarily complex if it'd manage multiple projects at once
3. ease of use - instante/necromancer would be automatically (optionally) installable with instante/skeleton project

N

## Proposed minimum functional requirements:

1. manage composer packages:
    * display and configure basic composer.json properties (project name, version, license etc., min. PHP version,...)
    * install everything as given by composer.lock (run "composer install")
    * display list of installed packages and if an update is available for each one
    * update selected composer package
    * add new composer dependency
        * smart search with typeahead using some integrated packagist api is welcomed)
        * selecting between require/require-dev/suggest sections is welcomed
    * remove composer package

2. similarly manage bower dependencies (note that bower has no alternative to .lock file, specifying exact version in bower.json is advised)

3. manage database model (currently, Instante has only Doctrine integration):
    * see current database migration version from DB / compare with lastest version from migrations directory
    * execute migrations (purge temp dir, do the migration, regenerate proxies)
    * preview and create new migration (and disallow creating new migration if database is not migrated to lastest version)
    * validate schema (purge cache, regenerate proxies, php index.php orm:validate-schema)

4. manage project workflow
    * update project from repo (pull, composer install, bower install, migrate)

5. provide access to logged exceptions