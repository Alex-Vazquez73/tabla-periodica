# Versión web: ¿Hay otra tabla periódica?

Esta carpeta es un paso intermedio: no se copia a mano al repo.

## Cómo se publica

Desde el 2026-12-06, `https://alex-vazquez73.github.io/tabla-periodica/` abre la **app de lectura** y este ensayo de corrido vive en `https://alex-vazquez73.github.io/tabla-periodica/texto/`. Copiar esta carpeta al repo pondría el ensayo en la portada y borraría la app.

Se publica desde `Publicados/`:

```bash
python3 publicar.py --push "qué cambió"
```

Ese script corre `src/publicar.py`, construye la app y copia todo al clon del repo (`~/Sitio/tabla-periodica`). El mapa queda en `https://alex-vazquez73.github.io/tabla-periodica/mapa/`.

## Qué hay aquí

| Archivo | Qué es | En el sitio |
|---|---|---|
| `index.html` | El ensayo completo, con índice y figuras | `texto/` |
| `mapa/index.html` | El mapa interactivo (su «← Leer el ensayo completo» lleva a la app) | `mapa/` |
| `figuras/` | Las 13 figuras del ensayo | `figuras/` |

Generado el 2026-12-22 con `src/publicar.py` a partir de `2026-12-05_tabla-periodica-alternativa_ensayo.md`.
