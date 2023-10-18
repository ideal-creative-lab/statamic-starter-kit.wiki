The `install:tool` command is a Laravel Artisan command designed to simplify the installation of two popular web development libraries: HTMX and LiveWire. This command streamlines the installation process for either library and optionally adds a live preview to your project.

## Usage
Use the following Artisan command to start:
`php artisan install:tool`

## Description

This command facilitates the installation of either HTMX or LiveWire libraries in your Laravel project. It also provides an option to add a live preview feature to your project.

Options and Prompts:

* **Choose a library to install**: The command presents a choice between 'HTMX' and 'LiveWire.' You can select one of these libraries.
* **Add live preview (y/n)**: You can choose whether to add a live preview feature. Enter 'y' for yes or 'n' for no.

## Installation Details

**HTMX Installation**

If you choose to install HTMX, the command will:

* Install necessary JavaScript packages using NPM.
* Update your site.js file to import Alpine.js, HTMX, and Alpine Morph.

**LiveWire Installation**

If you choose to install LiveWire, the command will:

* Install the jonassiewertsen/statamic-livewire package using Composer
* Copy a stub view file (layout.antlers.stub) to resources/views/layout.antlers.html.

**Adding a Live Preview**

If you select 'y' to add a live preview, the command will append the contents of a live preview stub to the layout.antlers.html file in your project's resources/views directory.