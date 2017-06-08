# Comandos de Instalação


No diretório raiz de onde o Moodle está instalado os plugins devem ser instalados.

Exemplo de diretório raiz do Moodle:

```sh
/home/deploy/moodle/
```
No diretoório acima os comandos abaixo devem ser digitados:

```sh
git submodule add https://github.com/UFSC/moodle-report-unasus.git report/unasus
git submodule add https://github.com/UFSC/moodle-local-relationship.git local/relationship
git submodule add https://github.com/UFSC/moodle-local-tutores.git local/tutores
``` 
Plugin opcional

```sh
git submodule add https://github.com/UFSC/moodle-enrol-relationshipgit enrol/relationship
git submodule add https://github.com/UFSC/moodle-local-report_config.git local/report_config
```


