# Laravel Multi-Tenancy Demo

This repository demonstrates how to implement multi-tenancy in a Laravel application using the [stancl/tenancy](https://github.com/stancl/tenancy) package.

## Features

- **Tenant Management**: Create, update, and delete tenants.
- **Domain Management**: Assign and manage domains for tenants.
- **Central and Tenant Databases**: Separate database management for tenants.
- **Dynamic Tenant Resolution**: Automatically resolve tenants based on their domains.

## Requirements

- PHP 8.1+
- Laravel 10.x
- MySQL 5.7+ or MariaDB equivalent
- Composer

## Demo

### Tenant List Page
![Tenant List Page](https://github.com/kishanbusa4u/LaravelMutiTenancyDemo/blob/main/images/tenant-list.png)

### Create Tenant Page
![Create Tenant Page](https://github.com/kishanbusa4u/LaravelMutiTenancyDemo/blob/main/images/tenant-create.png)

# Installation Guide

Follow these steps to set up the Laravel Multi-Tenancy project.

## Prerequisites

- Ensure you have PHP, Composer, and MySQL installed on your system.

## Steps

1. **Clone the Repository**:
    ```bash
    [git clone https://github.com/kishanbusa4u/LaravelMutiTenancyDemo.git
    cd LaravelMutiTenancyDemo
    ```

2. **Install Dependencies**:
    ```bash
    composer install
    npm install
    npm run dev
    ```

3. **Set Up Environment**:
    Copy the `.env.example` file to `.env` and configure the database settings.
    ```bash
    cp .env.example .env
    ```

4. **Run Migrations**:
    Run migrations for the central database and seed the data.
    ```bash
    php artisan migrate --seed
    ```

5. **Publish Package Configurations**:
    Publish the configuration files for the `stancl/tenancy` package.
    ```bash
    php artisan vendor:publish --tag=tenancy-config
    ```

6. **Serve the Application**:
    ```bash
    php artisan serve
    ```

    Visit [http://localhost:8000](http://localhost:8000) to access the application.


## Installation

See the [Installation Guide](./Installation-Guide) for detailed steps to set up the project.

# Tenant Management

This project provides a tenant management interface where you can create, edit, and delete tenants.

## Accessing the Tenant Management Page

1. Log in to the application.
2. Navigate to the "Tenants" section from the dashboard.

## Features

- **Create Tenant**:
    - Click on the "Create Tenant" button.
    - Fill in the tenant's details (company name, name, email, domains).
    - Save the tenant.

- **Edit Tenant**:
    - Click the "Edit" button next to a tenant's name.
    - Update the details and save.

- **Delete Tenant**:
    - Click the "Delete" button next to a tenant's name.
    - Confirm the deletion.

## Domain Management

Each tenant can have one or more associated domains. These domains resolve to the tenant's database.

- Add domains while creating or editing a tenant.
- Domains are listed under the tenant's details.

# Multi-Tenancy Features

This project leverages the `stancl/tenancy` package to provide advanced multi-tenancy capabilities.

## Central vs. Tenant Databases

- **Central Database**: Stores user accounts, tenant details, and system-wide settings.
- **Tenant Database**: Separate database for each tenant containing their specific data.

## Automatic Tenant Resolution

- Tenants are resolved dynamically based on their domains.
- Example: A tenant with the domain `tenant1.example.com` will automatically load their data.

## Middleware

The project uses tenancy middleware to:
- Automatically switch databases.
- Restrict access to tenant-specific data.

## Tenant Creation Command

You can create tenants using the command-line interface:
```bash
php artisan tenants:create --name="Tenant Name" --email="tenant@example.com"

# License

This project is open-source and available under the MIT license.

See the [LICENSE](../LICENSE) file for more details.

