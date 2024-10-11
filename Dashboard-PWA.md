Dashboard PWA es la Progressive Web App del proyecto cuya función es ser una interfaz amigable para el control y visualización del estado del sistema. 

El stack utilizado es:
- **NextJs:** Framework de React utilizado para crear aplicaciones web, en este caso con funcionalidades que permiten la instalación en distintos dispositivos en forma de PWA, para una mejor experiencia de usuario.
- **shadcn/ui:** Conjunto de componentes de UI que permiten alta personalización y rápido desarrollo, facilitando la creación de interfaces elegantes y funcionales.
- **Serwist:** Librería que facilita la utilización de Service Workers con NextJs, permitiendo la implementación de la aplicación como una PWA.

![Application Screenshot](https://github.com/user-attachments/assets/3c63cfce-84bd-4ec5-bfcd-2bdc1fdbaef1)

## Estructura del proyecto
```dashboard-pwa
|_ public
  |_ manifest.json: Contiene la configuración de la aplicación como PWA. (Iconos, path de inicio, nombre, etc).
|_ src
  |_ app: La carpeta que contiene las rutas de la aplicación. Para mayor detalle consultar [NextJs App Router.](https://nextjs.org/docs/app)
    |_ components
      |_ app: La carpeta que contiene los átomos y [client components](https://nextjs.org/docs/app/building-your-application/rendering/client-components) utilizados en la aplicación.
      |_ ui: Elementos de UI de la librería Shadcn. La forma más simple de utilizar esta librería es copiando sus componentes en esta carpeta. ([Ver documentación](https://ui.shadcn.com/docs)).
    |_ contexts: La carpeta que contiene los [Context Hooks](https://react.dev/learn/passing-data-deeply-with-context), que permiten compartir estado y funcionalidad entre componentes.
    |_ lib: La carpeta que contiene distintas utilidades necesarias en distintos puntos de la aplicación.
  |_ sw.ts: En este archivo se encuentra el Service Worker principal de la aplicación.
```

## Dónde empezar
Para correr la aplicación localmente alcanza con instalar las dependencias y correr el modo desarrollo:

`npm install && npm run dev`

o

`yarn install && yarn dev`

o 

`pnpm install && pnpm run dev`

o 

`bun install && bun run dev`

Para iniciar la aplicación en un container de docker:

`docker build --build-arg ENV_VARIABLE=value1 --build-arg NEXT_PUBLIC_ENV_VARIABLE=value2 -t my-app .`
`docker run -p 3000:3000 -e ENV_VARIABLE=value1 -e NEXT_PUBLIC_ENV_VARIABLE=value2 my-app`