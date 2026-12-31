# prelegal

Plataforma SaaS para redactar contratos legales comunes a partir de plantillas, con la ayuda de un chat de IA.

> Los documentos generados son **borradores** y deben ser revisados por un profesional legal antes de usarse.

## Funcionalidades

- Chat de IA que ayuda a elegir el documento y a completar sus campos.
- Descarga en PDF cuando todos los campos están completos.
- Registro e inicio de sesión.
- Historial de documentos generados por usuario ("Mis documentos").

## Documentos disponibles

El catálogo está en [`catalog.json`](catalog.json) y las plantillas en [`Templates/`](Templates/):

- Mutual Non-Disclosure Agreement
- Cloud Service Agreement
- Service Level Agreement
- Data Processing Agreement
- Design Partner Agreement
- Professional Services Agreement
- Partnership Agreement
- Business Associate Agreement
- Software License Agreement
- Pilot Agreement
- AI Addendum

## Tecnología

- **Backend:** Python 3.12+, FastAPI y SQLite, gestionado con [uv](https://docs.astral.sh/uv/) (`backend/`).
- **Frontend:** Next.js (export estático), React y Tailwind CSS (`frontend/`).
- **IA:** LiteLLM a través de OpenRouter, con Cerebras como proveedor de inferencia.
- **Despliegue:** un único contenedor Docker que sirve la API y el frontend.

## Puesta en marcha

Necesitas Docker y una clave de API de [OpenRouter](https://openrouter.ai/).

1. Crea un archivo `.env` en la raíz del proyecto (no lo subas al repositorio):

   ```
   OPENROUTER_API_KEY=tu_clave
   ```

2. Arranca la aplicación con el script de tu sistema:

   ```bash
   scripts/start-mac.sh        # Mac
   scripts/start-linux.sh      # Linux
   scripts/start-windows.ps1   # Windows (PowerShell)
   ```

3. Abre http://localhost:8000.

Para detenerla:

```bash
scripts/stop-mac.sh         # Mac
scripts/stop-linux.sh       # Linux
scripts/stop-windows.ps1    # Windows (PowerShell)
```

> La base de datos SQLite se crea desde cero en cada arranque: los usuarios y el historial no se conservan.

## Pruebas

```bash
# Backend
cd backend
uv run pytest

# Frontend
cd frontend
npm install
npm test           # pruebas unitarias (Vitest)
npm run test:e2e   # pruebas end-to-end (Playwright)
```

## Privacidad

Los mensajes del chat y los valores de los campos se envían a servicios externos (OpenRouter y Cerebras) para generar las respuestas. No introduzcas datos personales reales ni información confidencial sin haber evaluado antes las condiciones de tratamiento de esos proveedores.

## Licencia

El código tiene su licencia en [`LICENSE`](LICENSE). Las plantillas son adaptaciones de los acuerdos estándar de [Common Paper](https://github.com/CommonPaper) y se distribuyen bajo [CC BY 4.0](Templates/LICENSE.md).
