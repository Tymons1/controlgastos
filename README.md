# 💰 Control de gastos por WhatsApp

Le escribes a un número de WhatsApp como hablas normalmente:

```
compra comida 20.000
```

y te responde:

```
🔴 Gasto registrado: $20.000
📝 Compra comida
🏷️ Comida · 🏦 cuenta

🏦 Cuenta: $2.317.700
💵 Efectivo: $241.000
Total: $2.558.700
```

Todo queda guardado en una base de datos. Además tienes un **panel web** con el saldo total, lo que hay en la cuenta y en efectivo, los gastos por categoría y por día, y la lista de movimientos (que puedes borrar o exportar a Excel/CSV).

---

## Qué entiende

| Escribes | Qué hace |
|---|---|
| `compra comida 20.000` | Gasto de $20.000 en *Comida* |
| `almuerzo 15k efectivo` | Gasto en efectivo |
| `uber 12 mil tarjeta` / `arriendo 1.200.000 por nequi` | Gasto que sale de la cuenta |
| `salario 3.500.000` | Ingreso en la cuenta |
| `me pagaron 200 lucas en efectivo` | Ingreso en efectivo |
| `+50.000 venta de ropa` | El `+` lo marca como ingreso |
| `retiro 100.000` / `saqué 50 mil del cajero` | Pasa plata de la cuenta al efectivo (no es gasto) |
| `consigné 80.000` | Pasa plata del efectivo a la cuenta |
| `saldo` | Saldo de la cuenta, el efectivo y el total |
| `hoy` | Lo que gastaste hoy |
| `resumen` | Ingresos, gastos y categorías del mes |
| `últimos` | Los últimos 10 movimientos |
| `borrar` | Deshace el último registro |
| `ajustar cuenta 1.200.000` | Corrige el saldo (útil al empezar o para cuadrar con el banco) |
| `ayuda` | Muestra esta lista en WhatsApp |

**Montos:** `20.000`, `20,000`, `$20.000`, `20k`, `20 mil`, `20 lucas`, `1,5 millones`, `2 palos`.
**Cuenta o efectivo:** si dices *efectivo*, *cash*… va a efectivo. Si dices *cuenta*, *tarjeta*, *débito*, *nequi*, *daviplata*, *transferencia*, *PSE*… va a la cuenta. Si no dices nada, usa `METODO_POR_DEFECTO` (por defecto `cuenta`) y te lo avisa en la respuesta.
**Categorías automáticas:** Comida, Transporte, Hogar y servicios, Salud, Entretenimiento, Compras, Educación, Mascotas, Deudas y bancos, Cuidado personal (y Salario, Ventas, Freelance… para ingresos). Puedes agregar palabras en `app/parser.py` → `CATEGORIAS_GASTO`.

> **Primer paso al empezar:** envía `ajustar cuenta <lo que tienes en el banco>` y `ajustar efectivo <lo que tienes en la billetera>`.

---

## 1. Probarlo en tu computador (5 minutos)

Necesitas Python 3.10 o más reciente.

```bash
cd gastos-whatsapp
python -m venv .venv
source .venv/bin/activate          # En Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env               # y edita PANEL_TOKEN
uvicorn app.main:app --reload --env-file .env
```

Abre <http://localhost:8000/?token=TU_PANEL_TOKEN>. En la caja **"Registrar un movimiento"** puedes escribir exactamente lo mismo que enviarías por WhatsApp, sin haber conectado WhatsApp todavía.

¿Quieres ver el panel con datos de ejemplo? `DB_PATH=data/demo.db python scripts/cargar_demo.py` y arranca con `DB_PATH=data/demo.db`.

---

## 2. Publicarlo en internet

WhatsApp necesita una dirección pública (https) para enviarte los mensajes. Opciones:

- **Railway** (fácil): sube esta carpeta a un repositorio de GitHub → *New Project → Deploy from GitHub*. Usa el `Dockerfile` automáticamente. **Agrega un Volume montado en `/data`** para que la base de datos no se borre en cada despliegue. Pon las variables de `.env.example` en *Variables*.
- **Render, Fly.io o un VPS**: igual, con el `Dockerfile`. Lo importante es que tenga **disco persistente** en `/data` (en planes sin disco, la base se pierde al reiniciar).
- **Solo para pruebas**: `ngrok http 8000` te da una URL pública temporal hacia tu computador.

Revisa los precios actuales de cada servicio antes de elegir.

---

## 3. Conectar WhatsApp (elige una opción)

### Opción A — Twilio (la más rápida para probar)

1. Crea una cuenta en twilio.com → *Messaging → Try it out → Send a WhatsApp message*.
2. Desde tu celular envía el código `join xxxx-xxxx` al número del sandbox que te muestran.
3. En *Sandbox settings*, en **"When a message comes in"** pon `https://TU-DOMINIO/webhook/twilio` (método POST).
4. Variables: `TWILIO_AUTH_TOKEN` (está en la consola de Twilio) y `PUBLIC_URL=https://TU-DOMINIO`. Con eso el servidor rechaza mensajes que no vengan de Twilio.

El sandbox es para pruebas: cada cierto tiempo pide volver a enviar el `join`. Para uso permanente necesitas registrar un remitente de WhatsApp en Twilio (con costo por mensaje).

### Opción B — Meta WhatsApp Cloud API (oficial)

1. En developers.facebook.com crea una app de tipo *Business* y agrega el producto **WhatsApp**.
2. En *WhatsApp → API Setup* verás un **número de prueba**, su **Phone number ID** y un token temporal. Agrega tu celular como destinatario permitido.
3. En *WhatsApp → Configuration → Webhook*:
   - Callback URL: `https://TU-DOMINIO/webhook/meta`
   - Verify token: el mismo valor que pongas en `META_VERIFY_TOKEN`
   - Suscríbete al campo **messages**.
4. Variables: `META_VERIFY_TOKEN`, `META_ACCESS_TOKEN`, `META_PHONE_NUMBER_ID` y `META_APP_SECRET` (en *App settings → Basic*; sirve para verificar que los mensajes vienen de Meta).
5. El token temporal dura poco. Para que funcione siempre, crea un **System User** en Meta Business Suite y genera un token permanente con permisos `whatsapp_business_messaging`.

Como tú escribes primero, las respuestas del bot caen dentro de la ventana de atención al cliente de 24 horas. Consulta la tabla de precios vigente de WhatsApp Business para tu país.

### En ambos casos

Pon tu número en `NUMEROS_PERMITIDOS` (ej. `573001234567`) para que nadie más pueda registrar movimientos en tu cuenta.

---

## Estructura

```
app/
  parser.py     ← entiende el mensaje (montos, gasto/ingreso, cuenta/efectivo, categoría)
  bot.py        ← decide qué hacer y arma la respuesta de WhatsApp
  db.py         ← base de datos SQLite: movimientos, saldos, resúmenes
  main.py       ← servidor: webhooks de Twilio y Meta, API y panel
  static/index.html ← panel web
scripts/cargar_demo.py
tests/test_parser.py   ← 45 pruebas del intérprete (pytest)
```

**Cómo se calcula el saldo:** cada movimiento tiene un `metodo` (cuenta o efectivo). Ingresos y ajustes suman, gastos restan, y los retiros/consignaciones restan de un lado y suman al otro, así que no cuentan como gasto.

**API** (requiere el encabezado `x-token` o `?token=`):
`GET /api/resumen?mes=2026-12` · `GET /api/movimientos?mes=2026-12` · `DELETE /api/movimientos/{id}` · `POST /api/mensaje {"texto": "..."}` · `GET /api/exportar.csv`

## Ideas para después

- Tarjeta de crédito como un tercer "bolsillo" (deuda) separado de la cuenta.
- Presupuestos por categoría con alerta por WhatsApp al pasarte.
- Leer fotos de recibos o notas de voz.
- Cambiar SQLite por PostgreSQL si lo usarán varias personas.
