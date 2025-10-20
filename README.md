# Ruuf – ¿Cuántos paneles caben?

Solución en **Next.js (Pages Router) + TypeScript**.  
Algoritmo principal: **MaxRects (Best Short Side Fit)** con rotación permitida.  
Incluye baselines de grilla y una página (opcional) para techo **triangular**.

## Instalación y ejecución

# Clonar el repositorio:

git clone https://github.com/<usuario>/ruuf-pack.git
cd ruuf-pack


# Instalar dependencias:

npm install


# Iniciar el entorno de desarrollo:

npm run dev


Abrir en el navegador:

http://localhost:3000

## Tecnologías utilizadas

Next.js 14 (pages router)

React + TypeScript (frontend y lógica de cálculo)

API Routes para el backend (endpoints /api/pack y /api/pack-triangle)

CSS custom para un diseño oscuro, responsivo y moderno

SVG para renderizar visualmente los paneles sobre el techo

## Uso

1️⃣ Modo Rectangular

Ingresar dimensiones del techo (x, y) y del panel solar (a, b).

Presionar Calcular para ver:

El número máximo de paneles posibles.

Un gráfico SVG mostrando su distribución.

2️⃣ Bonus Triangular (isósceles)

Ir al bonus mediante el botón “Ir al bonus →”.

Ingresar base (x) y altura (h) del triángulo.

Ver la disposición adaptada a la forma del techo.

Ambas vistas son totalmente responsivas y utilizan un modo oscuro elegante.


## Detalles técnicos

El cálculo se basa en un empaque por filas, considerando ambas orientaciones de los paneles y seleccionando la configuración que maximiza la cantidad total.

En el bonus triangular, la anchura disponible por fila se ajusta según la pendiente del techo, manteniendo la alineación central.

La visualización SVG es dinámica y se ajusta automáticamente al ancho disponible del contenedor.

## Autor

Miu Alfaro — @Miussette

Desarrolladora Full Stack · Diseño UI/UX · Innovación en Energías y Software# ruuf-pack-prueba
