# Cómo contribuir

## Dónde

Los cambios se proponen en [GitHub](https://github.com/seguidodoblado/telegraph-writer): incidencias para errores y propuestas, *pull requests* para código. GitLab es un espejo del código.

## Probar cambios

```bash
sudo apt install python3 python3-gi gir1.2-gtk-4.0
python3 telegraph_writer.py
```

Para verificar el empaquetado: `./build-deb.sh` (ver [Empaquetado](Packaging)).

## Proponer cambios

1. Crea una rama desde `main`.
2. Haz cambios pequeños y con un solo propósito por *pull request*.
3. Comprueba que la aplicación arranca y que el `.deb` se construye.
4. Si cambia el comportamiento visible, actualiza el wiki.

## Qué no subir

- `.deb-stage/`, `__pycache__/` ni `*.py[cod]` (los excluye `.gitignore`).
- `~/.config/telegraph-writer/config.json`: contiene el access token.
- El `.deb` final: se publica en las *Releases*, no en el repositorio.

## Estilo

- Python 3 con PyGObject/GTK4, sin dependencias nuevas salvo necesidad justificada.
- Respeta la licencia [GPL](https://github.com/seguidodoblado/telegraph-writer/blob/main/LICENSE) del proyecto.
