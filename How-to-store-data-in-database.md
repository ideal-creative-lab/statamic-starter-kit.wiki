The `set-storage:db` command is a Laravel Artisan command created to configure storage settings for your Statamic project in the database. This command provides two options: storing only user data in the database or storing all data, including user data, in the database.

## Usage
Use the following Artisan command to start:
`php artisan set-storage:db`

> [!IMPORTANT]
> Before running the command, make sure you have configured your database settings!

## Description

This command allows you to configure database storage settings for your Laravel project, providing the flexibility to choose what data is stored in the database.

## Options and Prompts

Select data to store in the database: The command presents a choice between 'Only users data' and 'All data.' You can select one of these options.