Consiste en mostrar sobre un plano de La Torrassa los precios medios de pisos parecidos al que busca el usuario para saber si es justo o abusivo.

**Riesgo detectado:**

- **Sobrecarga de memoria RAM y procesador:** Si la web intenta mostrar un mapa lleno de pisos al mismo tiempo, un móvil antiguo se quedará sin memoria y se bloqueará o cerrará solo.

**Requisito de diseño previo:**

- **Interfaz minimalista sin renderizado gráfico:** En lugar de ese mapa pesado, la pantalla solo mostrará un cuadro sencillo para escribir los datos y un indicador de colores muy simple para dar el resultado. Así gastará muy pocos recursos y funcionará rápido en cualquier teléfono.
