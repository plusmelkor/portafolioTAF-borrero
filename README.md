# Asesor de Portafolios Inteligentes · modelo del TAF · v3.0-A1.5 · Caso TAF Familia Álvarez Segovia

Curso 012755 Construcción de Portafolios Inteligentes · CENTRUM PUCP

Servidor que recibe del agente de Copilot Studio el monto, el perfil de riesgo y la
pérdida máxima tolerada, y devuelve el reparto del portafolio, su riesgo (VaR, CVaR y
máxima caída), la prueba fuera de muestra y el backtest frente al S&P 500. Desde la
versión 1.1 también guarda el informe que redacta el agente y entrega un enlace para
descargarlo como archivo .md; desde la versión 1.2 entrega además un segundo enlace con el
informe en Word (.docx).

| Archivo | Qué contiene |
|---|---|
| modelo.py | Todo el cálculo financiero |
| app.py | El servidor (FastAPI): rutas /health, /analizar, /informe, /descargar y /descargar/{id}/word |
| precios.csv | Precios de cierre ajustados de Yahoo Finance, 2015-2024 |
| graficos.py | Los seis gráficos del informe en Word, al estilo TradingView |
| requirements.txt | Bibliotecas que instala Railway (incluye python-docx y matplotlib para el Word) |
| Procfile | Comando con que Railway arranca el servidor |

Prueba local: `uvicorn app:app --reload` y abrir http://127.0.0.1:8000/docs

## Historial de versiones

| Versión | Cambio |
|---|---|
| 1.0 | Servidor con /health y /analizar |
| 1.1 | Rutas /informe y /descargar/{id}: el agente guarda su informe y entrega el enlace de descarga en .md |
| 1.2 | Ruta /descargar/{id}/word: el mismo informe se descarga también en Word (.docx); /informe devuelve los dos enlaces |
| 1.3 | El Word trae seis gráficos al estilo TradingView: reparto, velas del S&P 500, base 100, ganancias y pérdidas diarias con el VaR, backtest y caídas |
| 1.31 | Código comentado línea por línea en app.py, modelo.py (1.1) y graficos.py (1.1); el funcionamiento y las cifras no cambian |
| 3.0 | Numeración unificada del servidor, modelo.py y graficos.py con el material del curso; el funcionamiento y las cifras no cambian |
| 3.0-A1.4 | Adaptación para el Caso TAF Familia Álvarez Segovia (Aldo Borrero Rojas y Néstor Calderón Cárdenas, con autorización del docente): activos GOOG, AAPL, UNH, AXP, OXY y GLD; oro en los tres perfiles; seis métodos de reparto; mensajes para empresa o familia; pruebas con los datos del caso (USD 200 000 y pérdida máxima de USD 3 000) |
| 3.0-A1.5 | El perfil moderado pasa de pesos iguales a paridad de riesgo jerárquica (HRP), que respeta los dos límites de la familia: VaR al 95 % de USD 2 305 (límite USD 3 000) y máxima caída de −21,4 % (límite 33 %). app.py lee bien los montos con coma de miles («USD 200,000» y «USD 3,000») al armar los gráficos desde el texto del informe |
