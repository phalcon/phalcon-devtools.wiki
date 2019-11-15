All related commands that are executable inside CLI.

## Summary of current available commands

| Command | Alias | Description |
|---------|-------|-------------|
| `phalcon info`  | `phalcon i` | Show information about current environment (like OS, PHP versions and paths) |
| `phalcon commands` | `phalcon list`<br/>`phalcon enumerate` | Show list of available commands
| `phalcon controller` | `phalcon create-controller` | Create Controller class
| `phalcon module` | `phalcon create-module` | Create Module
| `phalcon model` | `phalcon create-model` | Create Model class
| `phalcon all-models` | `phalcon create-all-models` | Create Models basing on DB tables
| `phalcon project` | `phalcon create-project` | Create Phalcon project structure with folders and files
| `phalcon scaffold` | `phalcon create-scaffold` | Creates a scaffold from a database table
| `phalcon migration` | `phalcon create-migration` | Create Migration class
| `phalcon webtools` | `phalcon create-webtools` | Trigger creation/deletion of WEB Tools files inside project
| `phalcon serve` | `phalcon server` | Enable Built-in PHP Web-server
| `phalcon console` | `phalcon shell`<br/>`phalcon psysh` | Enter to interactive shell for executing PHP code

## Full use case template

| # | Step | Expected Results | Additional notes |
|----|------|------------------|------------------|
| 1   | `phalcon info` | Output OS/PHP versions | |
| 2   | `phalcon commands` | Output list of available commands | |
| 3   | `phalcon controller` | Output information with Help, Usage, Arguments and Options | |
| 3.1 | `phalcon controller help` | Output information with Help, Usage, Arguments and Options | |
| 3.2 | `phalcon controller [name] [directory]` | TODO | |
| 3.3 | `phalcon controller --name=[name]` | TODO | |
| 3.4 | `phalcon controller --namespace=[namespace]` | TODO | |
| 3.5 | `phalcon controller --directory=[directory]` | TODO | |
| 3.6 | `phalcon controller --output=[output-directory]` | TODO | |
| 3.7 | `phalcon controller --base-class=[base-class]` | TODO | |
| 3.8 | `phalcon controller --force` | Rewrite controller file class | |
| 3.9 | `phalcon controller --help` | Output information with Help, Usage, Arguments and Options | |
| 4   | `phalcon module` | TODO | | 
| 4.1 | `phalcon module [name]` | TODO | |
| 4.2 | `phalcon module --name=[name]` | TODO | |
| 4.3 | `phalcon module --namespace=[namespace]` | TODO | |
| 4.4 | `phalcon module --output=[dir]` | TODO | |
| 4.5 | `phalcon module --config-type=[type]` | TODO | |
| 4.6 | `phalcon module --template-path=[path]` | TODO | |
| 4.7 | `phalcon module --help` | TODO | |
 
 