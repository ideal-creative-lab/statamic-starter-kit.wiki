## Introduction

**Statamic Starter Kit** is a collection of tools and libraries to make developing your Statamic projects easier. This set includes several useful packages and tools that will help you quickly get started and easily develop web applications in Statamic.

> [!IMPORTANT]
> Before contributing to the project, please, carefully read through this README document.

### Prerequisites
To run the project, you need to install [PHP](https://www.php.net/manual/en/install.php) and dependency manager
[Composer](https://getcomposer.org) first.

#### Installation:

1.  Before installation, you can choose between clean up project and installing over existing files (layout.antlers.stub and User model can be overwritten).
    
    Recommended installation on a clean statamic project.
    
    ```zsh
    php please starter-kit:install ideal-creative-lab/statamic-starter-kit
    ```

2. Run command for installation of [HTMX or LiveWire](https://github.com/ideal-creative-lab/statamic-starter-kit-dev/wiki/How-to-install-HTMX-LiviWire):
    ```zsh
    php artisan install:tool
    ```

3. If you want to [store data in database](https://github.com/ideal-creative-lab/statamic-starter-kit-dev/wiki/How-to-store-data-in-database) instead of files then run following command:
    ```zsh
    php artisan set-storage:db
    ```
    > [!IMPORTANT]
    > Before running the command, make sure you have configured your database settings!

4. For hot reloading you can use Bun:
    ```zsh
    bun run dev
    ```

## Contribute
See [CONTRIBUTING.md](CONTRIBUTING.md) for ways to get started.
