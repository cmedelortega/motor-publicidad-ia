# Creative Content Engine Pro · Motor de Publicidad con IA

> Genera creatividades publicitarias completas — imágenes y video — a partir de una sola foto de producto, usando los modelos generativos de Google (Gemini, Imagen 4 y Veo 3.1).

**🔗 Demo en vivo:** https://cmedelortega.github.io/motor-publicidad-ia
**🧰 Stack:** HTML + JavaScript vanilla (single-file, sin build) · Google Gemini API · Vertex AI (Imagen 4 / Veo 3.1)
**🤖 Construido con:** desarrollo asistido por IA (Claude Code)

![Creative Content Engine Pro](screenshots/cover.png)

---

## El problema

Producir un set de creatividades para una campaña (product shots, lifestyle, hero banners, video) implica brief, fotógrafo, set, edición y días de trabajo. Para un pequeño negocio o un marketer, eso es caro y lento.

## La solución

Una herramienta web que convierte **una foto de producto** en un set publicitario listo para varias plataformas, en minutos:

1. **Análisis del producto con visión de Gemini.** Subes una imagen y el modelo extrae descripción, atributos y contexto automáticamente.
2. **Generación de prompts creativos** por tipo de contenido (Product Shot, UGC/Lifestyle, Hero/Banner, Flat Lay, Con Modelo, Cinematic, Antes/Después, Unboxing).
3. **Generación de imágenes** con el modelo elegido: Nano Banana (`gemini-2.5-flash-image`), Nano Banana Pro (4K), Imagen 4 e Imagen 4 Fast.
4. **Generación de video** desde una imagen con **Veo 3.1** — duración 4/6/8 s, formato 16:9 o 9:16, con diálogo/audio e instrucciones de cámara opcionales.
5. **Galería de gestión** con filtros (sin revisar, aprobados, con video, favoritos), regeneración por ítem, lightbox y **export ZIP** de toda la campaña.
6. **Historial de campañas** persistido en el navegador.

Plantillas por industria (belleza, alimentos, limpieza, tecnología, moda, bebidas) y plataformas predefinidas (Instagram 1:1, Reels/TikTok 9:16, YouTube 16:9).

## Por qué es interesante técnicamente

- **Single-file, zero-backend.** Todo el producto vive en un `index.html` con JavaScript vanilla — sin framework ni paso de build. Fácil de auditar, desplegar y mantener.
- **Privacidad por diseño.** Las API keys del usuario se guardan en el navegador (`localStorage`); no hay servidor que las vea ni las almacene.
- **Orquestación de modelos heterogéneos.** Combina la API de Gemini (AI Studio) para visión y prompts, y Vertex AI para Imagen 4 y Veo 3.1, incluyendo **subida de archivos a la Files API** y **polling de operaciones de larga duración** para el video.
- **UX de producción real:** drag & drop, estados de progreso, cancelación, toasts, regeneración y exportación.

## Cómo probarlo

El demo es funcional pero requiere **tus propias claves de Google** (no se incluyen por seguridad):

1. Abre el [demo en vivo](https://cmedelortega.github.io/motor-publicidad-ia).
2. **Gemini API Key (AI Studio):** créala en https://aistudio.google.com/apikey — habilita análisis y generación de imágenes con Nano Banana.
3. **Google Cloud API Key (opcional):** desde https://console.cloud.google.com con Vertex AI habilitado — necesaria para Imagen 4 y Veo 3.1.
4. Sube una foto de producto, elige tipos de contenido y genera.

> Las claves se quedan en tu navegador. Puede haber costos en tu cuenta de Google según el uso de los modelos.

## Capturas

| Interfaz principal |
|---|
| ![Interfaz completa](screenshots/full.png) |

---

*Proyecto de portafolio · Desarrollo asistido por IA · 2026*
