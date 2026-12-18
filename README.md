# App Users

![](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)![](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)![](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E)![](https://img.shields.io/badge/jQuery-0769AD?style=for-the-badge&logo=jquery&logoColor=white)![](https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white)

A user management CRUD in Laravel: a REST API built with Laravel best practices, and a Blade frontend that consumes it.

## Getting started

```bash
git clone https://github.com/wesley-rfa/app_users.git
php artisan serve
```

## REST API

### API Resource routes
Controllers follow Laravel's resource methods (`index`, `show`, `store`, `update`, `destroy`), and the API routes are declared with `Route::apiResource`.

### Repository pattern
All user operations live in a repository, which keeps data access isolated from the rest of the application.

### Form Requests
Validation and authorization are encapsulated in Form Request classes: one for creating a user (`store`) and one for updating (`update`), both with standardized validation messages.

### Standard response format
A dedicated class builds every API response with the same structure:

1. **success**: boolean telling the client whether the operation succeeded
2. **data**: the payload returned by the API
3. **meta**: holds **apiVersion**, the current API version

HTTP status codes follow the standard.

![](public/examples/apiResponse.PNG)

### Error handling and logging
Errors are returned inside **data** with:

1. **errorCode**: an integer from an application Enum, so the frontend knows which kind of error happened
2. **errorMessage**: the main message to show to the user
3. **errorList**: every error found; for validation errors, this holds the message for each field

Errors are also logged, with separate log channels for the controllers and for the system as a whole, so every error can be traced.

![](public/examples/apiErrorResponse.PNG)

### Migration and model
The default `users` migration was changed to add `softDeletes` (the `deleted_at` column), so users are deleted logically. The `User` model was updated accordingly.

## Frontend

The views use Blade, reusing HTML with `@yield`, `@include`, `@extends` and `@section`. Requests to the API are made with JavaScript (AJAX with jQuery), and the layout uses Bootstrap.

## Tests

PHPUnit, with 10 tests (4 unit and 6 integration).

**Unit tests** (on the `User` model)
1. Traits in use
2. `fillable` attributes
3. Auto-increment is enabled
4. Casts

**Integration tests** (on the API)
1. User listing response
2. Validation of every field when saving a user
3. User is saved successfully
4. Name validation
5. Email validation
6. Password validation

![](public/examples/tests.PNG)

## Screenshots

The interface has a fixed side navigation menu.

**User list**, with view, edit and delete actions

![](public/examples/listUsers.PNG)

**User details**

![](public/examples/showUsers.PNG)

**Editing a user**

![](public/examples/editUsers.PNG)
![](public/examples/validateUpdateUser.png)

**Validation when creating a user**

![](public/examples/validateStoreUser.png)
![](public/examples/validateStoreUser2.png)
