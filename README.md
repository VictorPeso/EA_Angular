## Video de Presentación

Para entender mejor el funcionamiento y la estructura de este ejemplo, se ha preparado un video explicativo. Puedes verlo en YouTube:

[![Video explicativo del proyecto](https://img.youtube.com/vi/Thn_-lM6Sj8/0.jpg)](https://youtu.be/Thn_-lM6Sj8)

## IA Generativa:

En este proyecto se ha usado IA generativa, en este caso `ChatGPT`, con el fin de llegar a completar satisfactoriamente el ejercicio. Se ha empleado principalmente para:
 - Entender el codigo base.
 - Soporte con la creación de ficheros html en `organizacion-list/organizacion-list.html`
 - Buscar formas óptimas de resolver el ejercicio.

# MiniSpa

This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 21.2.0.

## Structure

```
src/
├── environments/
│   └── environment.ts
│
└── app/
    ├── app.ts
    ├── app.spec.ts
    ├── app.config.ts
    ├── app.config.server.ts
    ├── app.html
    ├── app.css
    ├── app.routes.ts
    ├── app.routes.server.ts
    │
    ├── models/
    │   ├── organizacion.model.ts
    │   └── usuario.model.ts
    │
    ├── services/
    │   ├── organizacion.service.ts
    │   ├── organizacion.spec.ts
    │   ├── usuario.service.ts
    │   └── usuario.spec.ts
    │
    ├── organizacion-list/
    │   ├── organizacion-list.ts
    │   ├── organizacion-list.html
    │   ├── organizacion-list.css
    │   └── organizacion-list.spec.ts
    │
    ├── usuario-list/
    │   ├── usuario-list.ts
    │   ├── usuario-list.html
    │   └── usuario-list.css
    │
    └── confirm-dialog/
        ├── organizacion-list.ts
        ├── organizacion-list.html
        ├── organizacion-list.css
        └── organizacion-list.spec.ts
```

---

## Development server

To start a local development server, run:

```bash
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

## Code scaffolding

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
ng generate component component-name
```

To generate a new interface (models), run:

```bash
ng generate interface interface-name
```

To generate a new service, run:

```bash
ng generate service service-name
```

To generate a new pipe, run:

```bash
ng generate pipe pipe-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

## Building

To build the project run:

```bash
ng build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

## Running unit tests

To execute unit tests with the [Vitest](https://vitest.dev/) test runner, use the following command:

```bash
ng test
```

## Running end-to-end tests

For end-to-end (e2e) testing, run:

```bash
ng e2e
```

Angular CLI does not come with an end-to-end testing framework by default. You can choose one that suits your needs.

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
