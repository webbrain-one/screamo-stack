# Remix Screamo Stack

![The Remix Screamo Stack](https://user-images.githubusercontent.com/33367713/173238887-19215227-1027-44f3-bf2d-3ff1306bfa81.png)

Aprende más sobre [Remix Stacks](https://remix.run/stacks).

```
npx create-remix --template 8bittitan/screamo-stack
```

## Qué hay en el stack

- [Despliegue en Vercel](https://vercel.com)
- [GitHub Actions](https://github.com/features/actions) para desplegar al fusionar (merge) en entornos de producción y staging
- Autenticación gestionada con [Remix Auth](https://github.com/sergiodxa/remix-auth). (email/contraseña y ejemplo de OAuth)
- ORM de base de datos con [Prisma](https://prisma.io)
- Base de datos [MySQL](https://www.mysql.com/) para ser utilizada con [PlanetScale](https://planetscale.com/)
- Estilos con [Tailwind](https://tailwindcss.com/)
- Pruebas unitarias con [Vitest](https://vitest.dev) y [Testing Library](https://testing-library.com)
- Formateo de código con [Prettier](https://prettier.io)
- Linting con [ESLint](https://eslint.org)
- Tipado estático con [TypeScript](https://typescriptlang.org)
- [Storybook](https://storybook.js.org/) para previsualización de componentes
- Pruebas de integración confiables con [Playwright](https://playwright.dev/)

¿No te convencen algunas partes del stack? ¡Haz un fork, cámbialo y usa `npx create-remix --template your/repo`! Hazlo tuyo.

## Desarrollo

- Configuración inicial:

  ```sh
  npm run setup
  ```

- Ejecutar la primera construcción (build):

  ```sh
  npm run build
  ```

- Iniciar servidor de desarrollo:

  ```sh
  npm run dev
  ```

Esto inicia tu aplicación en modo de desarrollo, reconstruyendo los assets cuando haya cambios en los archivos.

El script de semilla (seed) de la base de datos crea un nuevo usuario con algunos datos que puedes usar para comenzar:

- Email: `testaccount123@test.com`
- Contraseña: `password123`

### Código relevante:

Esta es una aplicación de notas bastante sencilla, pero es un buen ejemplo de cómo puedes construir una aplicación full stack con Prisma y Remix. La funcionalidad principal es crear usuarios, iniciar y cerrar sesión, y crear y eliminar notas.

- creación de usuarios, e inicio/cierre de sesión [./app/models/user.server.ts](./app/models/user.server.ts)
- creación y eliminación de widgets [./app/models/widget.server.ts](./app/models/widget.server.ts)
- autenticación de usuarios [./app/utils/auth.server.ts](./app/utils/auth.server.ts)
- sesiones de usuario y su verificación [./app/utils/session.server.ts](./app/utils/session.server.ts)

## Despliegue

Este Remix Stack está diseñado para ser desplegado con [Vercel](https://vercel.com/).

Vercel desplegará automáticamente un repositorio configurado en Github. Para comenzar, primero necesitamos inicializar un repo de git:

```sh
git init .
```

También necesitamos crear un nuevo [Repositorio de GitHub](https://repo.new), y luego agregarlo como el remoto de tu proyecto:

```sh
git remote add origin main
```

Una vez creado el repo, necesitamos crear nuestro primer commit y subir los cambios:

```sh
git add .
```

```sh
git commit -m "Initial commit"
```

```sh
git push --set-upstream origin main
```

Ahora que nuestro código ha sido subido, podemos comenzar a configurar Vercel. Primero debemos crear un nuevo proyecto desde el panel de control (asumiendo que ya tienes una cuenta):

```
// TODO: Add documentation on creating a DB and Vercel app
```

## Pruebas

### Vitest

Para pruebas de nivel inferior de utilidades y componentes individuales, usamos `vitest`. Tenemos ayudantes de aserción específicos de DOM a través de [`@testing-library/jest-dom`](https://testing-library.com/jest-dom).

### Playwright

Para pruebas de integración, usamos [Playwright](https://playwright.dev/) y específicamente pruebas en Chrome y FireFox.

### Verificación de Tipos

Este proyecto utiliza TypeScript. Se recomienda configurar TypeScript en tu editor para obtener una experiencia excelente con verificación de tipos y auto-completado. Para ejecutar la verificación de tipos en todo el proyecto, ejecuta `npm run typecheck`.

### Linting

Este proyecto utiliza ESLint para el linting. Esto está configurado en `.eslintrc.js`.

### Formateo

Usamos [Prettier](https://prettier.io/) para el auto-formateo en este proyecto. Se recomienda instalar un plugin del editor (como el [plugin de Prettier para VSCode](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)) para obtener auto-formateo al guardar. También hay un script `npm run format` que puedes ejecutar para formatear todos los archivos del proyecto.

¡Esto también formateará automáticamente por cada commit a través de un hook de commit de husky!

### Storybook

Usamos [Storybook](https://storybook.js.org/) para la previsualización de componentes. Para comenzar, simplemente ejecuta `npm run storybook` para iniciar Storybook localmente.

También usamos el [addon a11y](https://storybook.js.org/addons/@storybook/addon-a11y/) para asegurarnos de que nuestros componentes sean accesibles.
