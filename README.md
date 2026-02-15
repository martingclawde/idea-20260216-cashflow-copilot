# Cashflow Copilot (MVP)

Mini herramienta web (estática) para proyectar caja cuando tus clientes te pagan con términos tipo **Net-30/45**.

- Sin backend: corre 100% en el browser
- Guarda datos en `localStorage`
- Export/Import en JSON
- Gráfico + KPIs (mínimo, días en rojo, runway)

## Cómo correr

### Opción A: abrir el HTML

Abrí `index.html` en tu navegador.

### Opción B: server local (recomendado)

```bash
python3 -m http.server 5173
# luego: http://localhost:5173
```

## Deploy

Este repo usa GitHub Pages vía Actions (template `perm-test`). Al pushear a `main` se redeploya.
