# GA-PE-02 - SUM · Práctica experimental U2: elicitación y análisis de requisitos

**ISR-401 · UTEQ · Software, 4.º nivel · SPA 2026–2027 · Equipo CPR**

**PFC:** Plataforma de ventas con módulo de recomendación basado en IA para establecimientos eléctricos.

## Equipo

- Rivera Suarez Jonathan Javier
- Cedeño Avila Winston Damian
- Paca Pilataza Luis Alberto

## Estructura

- `main.tex`: informe principal.
- `referencias.bib`: referencias en estilo IEEE.
- `figuras/`: figuras y sus fuentes editables.
- `evidencias/manifiesto.md`: registro de las evidencias de campo con su huella SHA-256. Los originales no se publican.

## Compilación

Requisitos: TeX Live 2023 o superior (o MiKTeX) con `IEEEtran`, `biblatex` (estilo `biblatex-ieee`), `biber`, `babel` (español), `csquotes`, `booktabs`, `tabularx`, `graphicx`, `hyperref` y `xurl`. También compila en Overleaf eligiendo `GA/PE-02/main.tex` como documento principal.

Desde la carpeta `GA/PE-02`:

```bash
pdflatex -interaction=nonstopmode -halt-on-error main.tex
biber main
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

Resultado: `main.pdf`.
