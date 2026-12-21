# Números primos · Cazador de patrones · ARA 3311

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Descubre el patrón en números primos desde tres valores y predice un término lejano.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Descubre el patrón en números primos desde tres valores y predice un término lejano. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Tres valores caben en muchos patrones; el cuadrático es la apuesta honesta más simple.
- Si el crecimiento del salto es cero, es una sucesión aritmética simple.
- Predice lejos y prueba con un cuarto valor real antes de creer.
- Los patrones naturales aproximan; rara vez obedecen exacto.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:33110> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Primer valor** = `2.0`
- **Segundo valor** = `4.0`
- **Tercer valor** = `8.0`
- **Predecir término nº** = `12.0`

Salidas:

- **Término previsto**: `134.0`
- **Primer salto**: `2.0`
- **Crecimiento del salto**: `2.0`
- **Salto promedio**: `3.0`

```console
$ ./bin/ara3311 demo
Prime Numbers Pattern Finder
{"agent": "ara3311", "name": "Prime Numbers Pattern Finder", "inputs": [2.0, 4.0, 8.0, 12.0], "result": [134.0, 2.0, 2.0, 3.0]}
$ ./bin/ara3311 calculate 2.0 4.0 8.0 12.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3311","port":33110}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Es una ayuda lúdica de aprendizaje: las fórmulas son exactas para el modelo mostrado (pasos aritméticos, ajuste cuadrático de patrón, geometría de cuadrado/círculo), pero los patrones reales pueden romper el modelo. La probabilidad aquí es para dados, monedas y juego en clase: nunca consejo de apuestas. Verifica los resultados sorprendentes a mano; ahí está el aprendizaje.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (33xx · Living Math & Patterns).
