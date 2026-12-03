<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="marca/screenveil-logo-oscuro.jpg">
    <img src="marca/screenveil-logo-claro.jpg" alt="ScreenVeil by PROMPTU AI STUDIOS" width="520">
  </picture>
</p>

# 🛡️ ScreenVeil · Beta cerrada

**PROMPTU AI STUDIOS** · Del 3 al 17 de diciembre de 2026 · 10 cupos · Gratis

👉 **[Inscríbete aquí](https://tally.so/r/4axPdY)** · Página de la beta: [huggingface.co/spaces/PROMPTUAI/screenveil-beta](https://huggingface.co/spaces/PROMPTUAI/screenveil-beta)

Antes de reenviar una foto, creerle a una nota de voz o abrir un PDF, pásalo por ScreenVeil. Te dice si fue generado o editado con IA, si trae datos escondidos o si es peligroso abrirlo. Cada archivo sale con una alerta 🟢 🟡 🟠 🔴 y su código SHA-256.

## Qué revisa

| Archivo | Qué busca |
|---|---|
| Fotos | Imágenes hechas con IA, retoques de Google Fotos y Samsung, objetos o fondos borrados, credenciales C2PA |
| Voz | Voz clonada y la marca de agua AudioSeal. En pruebas internas detectó 80 de 80 voces de IA; en 110 notas de WhatsApp reales dio 2 falsas alarmas |
| Sonido entre agentes | Gibberlink (ggwave), tonos DTMF y ultrasonido, con el mensaje descifrado |
| Documentos | Macros, JavaScript, plantillas remotas, adjuntos ejecutables, PDF modificados después de firmados |
| Videos | La imagen y la pista de audio |
| ZIP y ejecutables | Abre el comprimido y revisa cada archivo. Lo que no se puede verificar nunca sale en verde |

## Cómo funciona la beta

1. Te inscribes (cupo de 10) y recibes tu código de probador.
2. Cumples 4 misiones cortas desde el celular:
   - **Misión 1 (3-5 dic):** fotos.
   - **Misión 2 (6-9 dic):** voz.
   - **Misión 3 (10-13 dic):** documentos.
   - **Misión 4 (14-16 dic):** videos y ZIP.
3. En cada resultado tocas **¿Acertó?** y nos dices si el veredicto fue correcto.
4. Respondes la encuesta final (16-17 dic, 5 minutos).

**Lo que recibes:** si completas 3 de las 4 misiones y la encuesta, tienes 50% de descuento en tu licencia personal, válido 60 días desde el lanzamiento.

## Reglas

- Es una beta: puede equivocarse, y para eso te necesitamos.
- Los archivos se analizan y se descartan. Solo guardamos el código del archivo y el veredicto.
- No subas archivos de otras personas sin su permiso.
- ¿Errores o ideas? Abre un *issue* en este repositorio o escribe en la pestaña [Community](https://huggingface.co/spaces/PROMPTUAI/screenveil-beta/discussions) de la página de la beta.

---
PROMPTU AI STUDIOS · Guatemala · team.promptuai@gmail.com
