# Cómo contribuir

## Dónde

Los cambios se proponen en [GitHub](https://github.com/seguidodoblado/telegraph-writer): incidencias para errores y propuestas, *pull requests* para código. GitLab es un espejo del código.

## Probar cambios

```bash
sudo apt install python3 python3-gi gir1.2-gtk-4.0 gir1.2-webkit-6.0
python3 telegraph_writer.py
```

Las pruebas automáticas no necesitan ventana ni red:

```bash
python3 -m unittest discover -s tests
```

Para verificar el empaquetado: `./build-deb.sh` (ver [Empaquetado](Packaging)).

## Proponer cambios

1. Crea una rama desde `main`.
2. Haz cambios pequeños y con un solo propósito por *pull request*.
3. Comprueba que las pruebas pasan, que la aplicación arranca y que el `.deb` se construye. Si tocas la interfaz o los temas, compruébalo además en pantalla, no solo leyendo el código.
4. Si cambia el comportamiento visible, actualiza el wiki.

### Revisión de coherencia con el wiki

Antes de dar por buena una *pull request*, comprueba que la documentación sigue describiendo el código:

- cada función, atributo y archivo citado en [Arquitectura](Architecture) debe existir todavía con ese nombre;
- si cambian los menús, la barra de herramientas, los diálogos o los mensajes de la barra de estado, actualiza [Uso](Usage);
- si cambian `debian/changelog`, `build-deb.sh` o las dependencias, actualiza [Empaquetado](Packaging) e [Instalación](Installation);
- un `grep` de los identificadores citados ayuda a localizar lo que hay que retocar:

```bash
grep -rnoE '`[A-Za-z_]+\(\)`|`[A-Z_]{3,}`' *.md | sort -u
```

## Qué no subir

- `.deb-stage/`, `__pycache__/`, `*.py[cod]` ni `*.deb` (los excluye `.gitignore`).
- `~/.config/telegraph-writer/config.json`: contiene el access token.
- El `.deb` final: se publica en las *Releases*, no en el repositorio.

## Código de conducta

La participación (incidencias, *pull requests*, debates) se rige por el [código de conducta](https://github.com/seguidodoblado/telegraph-writer/blob/main/CODE_OF_CONDUCT.md): comunicación respetuosa, sin insultos, acoso ni descalificaciones personales.

## Estilo

- Python 3 con PyGObject/GTK4, sin dependencias nuevas salvo necesidad justificada.
- Una sentencia por línea (sin encadenar con `;`) y la lógica que no depende de la ventana, como función de módulo con su prueba en `tests/`.
- Respeta la licencia [GPL](https://github.com/seguidodoblado/telegraph-writer/blob/main/LICENSE) del proyecto.
