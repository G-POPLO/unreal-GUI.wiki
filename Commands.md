# Commands

This document provides a comprehensive reference for all UNREAL-GUI command-line tools. These commands are primarily used for project management tasks, particularly project renaming.

## Overview

UNREAL-GUI provides a command-line utility called `renom.exe` that offers various subcommands for managing Unreal Engine projects. These commands can be used from the terminal or integrated into scripts for automated workflows.

## Command Structure

All UNREAL-GUI commands follow this basic structure:

```bash
renom <subcommand> [options] [arguments]
```

### Table of Contents

- [rename-project](#rename-project)
- [rename-plugin](#rename-plugin)
- [rename-module](#rename-module)
- [rename-target](#rename-target)

## rename-project

Renames an Unreal Engine project. This is the primary command for project renaming and should be followed by module and target renaming for C++ projects.

### Syntax

```bash
renom rename-project --project <PROJECT> --new-name <NEW_NAME>
```

### Parameters

| Parameter | Description | Required |
|-----------|-------------|----------|
| `--project <PROJECT>` | Path to the Unreal Engine project folder 
| `--new-name <NEW_NAME>` | New name for the project 

## rename-plugin

Renames a plugin within an Unreal Engine project.

### Syntax

```bash
renom rename-plugin --project <PROJECT> --plugin <PLUGIN> --new-name <NEW_NAME>
```

### Parameters

| Parameter | Description | Required |
|-----------|-------------|----------|
| `--project <PROJECT>` | Path to the Unreal Engine project folder 
| `--plugin <PLUGIN>` | Name of the plugin to rename 
| `--new-name <NEW_NAME>` | New name for the plugin 


## rename-module

Renames a C++ module within an Unreal Engine project. This command is typically used after `rename-project` for C++ projects.

### Syntax

```bash
renom rename-module --project <PROJECT> --module <MODULE_NAME> --new-name <NEW_MODULE_NAME>
```

### Parameters

| Parameter | Description | Required |
|-----------|-------------|----------|
| `--project <PROJECT>` | Path to the Unreal Engine project folder 
| `--module <MODULE_NAME>` | Name of the module to rename 
| `--new-name <NEW_MODULE_NAME>` | New name for the module 


## rename-target

Renames a C++ target within an Unreal Engine project. This command is typically used after `rename-project` and `rename-module` for C++ projects.

### Syntax

```bash
renom rename-target --project <PROJECT> --target <TARGET_NAME> --new-name <NEW_TARGET_NAME>
```

### Parameters

| Parameter | Description | Required |
|-----------|-------------|----------|
| `--project <PROJECT>` | Path to the Unreal Engine project folder 
| `--target <TARGET_NAME>` | Name of the target to rename 
| `--new-name <NEW_TARGET_NAME>` | New name for the target 



## C++ Project Rename Workflow

For C++ projects, the complete renaming process involves multiple steps:

1. **Rename the project** using `rename-project`
2. **Rename the module** using `rename-module` (the module name typically matches the original project name)
3. **Rename the targets** using `rename-target` (both base target and editor target)

### Before Using Commands

1. **Backup Your Project**: Always create a backup of your project before running rename commands
2. **Close Unreal Editor**: Ensure the Unreal Editor is closed when running rename commands
3. **Check Source Control**: If using source control, commit all changes before running rename commands
4. **Verify Paths**: Double-check all paths and parameters before executing commands

### After Using Commands

1. **Open Project in Unreal Editor**: Verify that the project opens correctly after renaming
2. **Rebuild the Project**: Rebuild the project to ensure all changes are applied correctly
3. **Test Functionality**: Test key functionality to ensure nothing is broken
4. **Update Source Control**: Commit the renamed project to source control


### Common Issues

1. **Command Not Found**: Ensure `renom.exe` is in your system PATH or you're running it from the correct directory
2. **Project File Not Found**: Verify the path to the file is correct
3. **Access Denied**: Ensure you have write permissions to the project directory
4. **Unreal Editor Open**: Close the Unreal Editor before running rename commands

### Error Messages




## Next Steps

- [Architecture](Architecture.md): Learn about the project's architecture
- [Converters](Converters.md): Reference for all value converters
- [Card Design](Card-Design.md): Understand the card-based UI design
- [Development Guidelines](Development-Guidelines.md): Coding standards and contribution guidelines
