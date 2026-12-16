# Sistema de Control de Rescate y Adopción - UI Kit (Design System)
Libreria de componentes visuales reutilizables desarrollada en **CSS3 puro** para estandarizar la linea grafica del Sistema de Control de Rescate y Adopción Animal (Actividad #5 - Unidad 3).
## Guia Básica de Uso
### 1. Vinculacion de la hoja de estilos
'''html
<link rel="stylesheet" href="style.css">
'''
## 2. Variable CSS (':root')
- '--color-primario' ('#1b6b50'):Acciones principales y cabeceras institucionales.
- '--color-secundario' ('#2b5b84'): Acciones secundarias y soporte visual.
- '--color-exito' (´#198754'): Estados favorables y urgencia baja.
- '--color-advertencia' ('#b45309'): Seguimiento activo y urgencia media.
- '--color-peligro' (#dc3545'): Alertas criticas y urgencia alta.

### 3. Clases de Componentes
- **Botones:** '.btn .btn--primary', 'btn .btn--secondary', 'btn .btn--danger'
- **Formulario:** '.form-group', '.form-label', '.form-control'
- **Alertas (Badges):** '.badge '.badge .badge--media', '.badge--baja'
- **Tarjetas (Cards):** '.card', '.card__header', '.card__body', '.card__footer'
