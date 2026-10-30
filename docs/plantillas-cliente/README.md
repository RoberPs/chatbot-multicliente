# Plantillas para el cliente

Tres documentos que se entregan a cada cliente al pasar de la demo a cliente definitivo
([alta paso a paso](../alta-cliente-paso-a-paso.md), «Paso a cliente definitivo»). Salen de los
que se prepararon para Centro Ejemplo el 2026-10-30, sin los datos de ese cliente.

| Plantilla | Para qué | Cuándo se entrega |
|---|---|---|
| [presupuesto.md](presupuesto.md) | Precio y condiciones, con dos opciones de pago | Primero, para que el cliente elija |
| [guia-uso.md](guia-uso.md) | Qué hace el asistente, derivaciones, coste, privacidad y puesta en marcha | Con el presupuesto o al aceptarlo |
| [contrato-encargo-tratamiento.md](contrato-encargo-tratamiento.md) | Contrato de encargo del tratamiento (art. 28 RGPD) | Antes de la puesta en marcha, revisado por un asesor |

## Cómo se usan

1. Copia las tres a una carpeta del cliente **fuera del repositorio** (llevan sus datos y tus
   precios pactados con él), o a un documento compartido de Claude Docs.
2. Sustituye `[Negocio]` por el nombre del cliente y rellena los huecos `[entre corchetes]`.
3. Revisa los bloques marcados **«Opcional:»**: se dejan, se adaptan o se borran según el cliente.
   Borra también la propia etiqueta «Opcional: …».
4. Exporta a PDF y revisa el PDF antes de enviarlo.

## Qué cambia de un cliente a otro

- **Sector.** Si el negocio puede recibir datos de salud (centros sanitarios, terapias,
  psicología…) o atiende a menores, deja los bloques opcionales de datos de salud y de menores del
  contrato y de la guía, y que el asesor fije la base jurídica del art. 9.2 RGPD. Si no, bórralos.
- **Quién paga el modelo.** Las plantillas suponen que el cliente usa **su propia cuenta** del
  proveedor y paga su consumo (decisión con Cliente A). Si un día se incluye en tu cuota, cambia
  «Qué paga el negocio aparte» del presupuesto, «Coste y límites» de la guía y el Anexo I del
  contrato («a nombre del RESPONSABLE» → «del ENCARGADO»).
- **Proveedor del modelo.** Solo Anthropic está declarado apto
  ([operación §4.3](../operacion-multicliente.md)). Si el cliente pide otro, evalúalo antes y
  cambia el proveedor en los tres documentos y en el Anexo II.
- **Canales.** Las plantillas cubren solo el chat web. WhatsApp va en presupuesto aparte.
- **Infraestructura del Anexo II.** Refleja la de 2026-10-30 (Hetzner, Cloudflare, Brevo, copias
  en el equipo del operador). Si cambia algo, se cambia aquí para todos los clientes.
- **Precios.** 400 € pago único, o 300 € + 90 €/año desde el segundo año; extras a 25 €/h. Son
  precios de arranque: revísalos con cada cliente según el trabajo real de su alta.

## Pendiente de decidir (vale para todos los clientes)

- **Plazo de las copias fuera del servidor** (cláusula 4 del contrato): `descargar-copias.ps1` no
  borra nunca las copias del PC ni del disco USB. Hay que fijar un plazo y aplicarlo, o justificar
  conservarlas.
- **Ubicación y mecanismo de transferencia** de Anthropic y Cloudflare (Anexo II), a confirmar en
  sus acuerdos de tratamiento de datos.
- **Facturación**: alta como autónomo o cooperativa de facturación; afecta al IVA y a la retención
  de IRPF del presupuesto.
