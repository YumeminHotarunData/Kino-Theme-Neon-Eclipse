# Neon Eclipse · tema cyberpunk para Kino

Tema para **toda la app** de Kino (celular, escritorio y TV) inspirado en el horizonte urbano nocturno con anillo neón rosa-magenta y destellos cian, con logotipo vectorial **KINO**, pantalla de presentación (`apiVersion` 26) y controles dinámicos en **Ajustes ▸ Apariencia ▸ Personalizar**.

No usa la red (`"hosts": []`) y no pide permisos. Guía oficial: <https://kinotvapp.github.io/kino-plugins/themes/>

## Variantes incluidas

| id | Nombre | Acento | Estilo |
|---|---|---|---|
| `neon-eclipse-horizon` | Horizonte Neón | `#FF2A85` | degradado oscuro `#090212` → `#2B083D`, bordes suaves, deriva activa |
| `neon-eclipse-magenta-grid` | Pulso Magenta | `#FF4DA6` | degradado `#0B0210` → `#330838`, bordes `2 dp`, experiencia ligera |
| `neon-eclipse-cyber-cyan` | Ciber Cian | `#5CE1E6` | degradado `#030914` → `#0B2340`, cortes rápidos de `80 ms`, experiencia ligera |
| `neon-eclipse-wallpaper` | Eclipse Urbano (Fondo) | `#FF2A85` | imagen de fondo `assets/background.png` (`dim: 0.5`), foco cian `#5CE1E6` |

## Opciones personalizables (Ajustes ▸ Apariencia ▸ Personalizar)

- **Tamaño de texto:** escala global (`typography.scale` de `0.90` a `1.25`) y escala de títulos (`typography.titleScale` de `0.95` a `1.25`).
- **Color y fondo:** selector de acento neón/cian y cambio de fondo.
- **Dinamismo y forma:** velocidad de transición (`motion.crossfadeMs`), zoom de foco (`motion.focusZoom`), redondeo de tarjetas (`shape.cardRadius`) y escala del botón de reproducción (`player.playButtonScale`).
