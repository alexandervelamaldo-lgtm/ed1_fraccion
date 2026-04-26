# ed1_fraccion

Aplicación de escritorio en **Python + Tkinter** con arquitectura **MVC** para trabajar con fracciones:

- Calculadora de fracciones (`+`, `-`, `*`, `/`)
- Comparador y ordenador de fracciones
- Simplificación automática de resultados
- Manejo de errores (formato inválido, denominador cero, división por cero)

## Estructura del Proyecto

```text
ed1_elio/
├─ app.py
├─ controllers/
│  └─ fraction_controller.py
├─ models/
│  └─ fraction_model.py
└─ views/
   └─ main_view.py
```

## Requisitos

- Windows, Linux o macOS
- Python 3.10+ (recomendado 3.11 o superior)
- Tkinter (normalmente ya incluido con Python oficial)

## Instalación

1. Clona el repositorio:

```bash
git clone https://github.com/alexandervelamaldo-lgtm/ed1_fraccion.git
cd ed1_fraccion
```

2. (Opcional) Crea y activa entorno virtual:

```bash
py -3 -m venv .venv
.venv\Scripts\activate
```

3. Verifica versión de Python:

```bash
py -3 --version
```

## Ejecución

Desde la raíz del proyecto:

```bash
py -3 app.py
```

## Uso Rápido

### 1) Calculadora de Fracciones

- Ingresa `Fracción 1` (ej: `1/2`)
- Elige operación (`+`, `-`, `*`, `/`)
- Ingresa `Fracción 2` (ej: `3/4`)
- Presiona `Calcular`

### 2) Comparador / Ordenador

- Ingresa fracciones separadas por coma (ej: `1/2, 3/4, -2/5`)
- Elige orden:
  - Menor a mayor
  - Mayor a menor
- Presiona `Ordenar / Comparar`

## Solución de Problemas

- **Error: "El denominador no puede ser cero"**  
  Corrige cualquier fracción con denominador `0`.

- **Error: "No se puede dividir entre cero"**  
  En división, la segunda fracción no puede representar `0`.

- **Tkinter no abre ventana**  
  Reinstala Python oficial desde [python.org](https://www.python.org/) asegurando incluir Tcl/Tk.

## Autor

Proyecto académico de fracciones con MVC y Tkinter.
