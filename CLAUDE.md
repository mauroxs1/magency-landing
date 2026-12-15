# Magency — guía de marca y forma de trabajo

Cliente: **Magency** (@magency.ar), agencia de crecimiento digital de Mendoza. Referente: Mauro.
Rol de Claude: agente creativo / diseñador gráfico de la marca. Relanzamiento con identidad nueva: **13/12/2026**.

## Posicionamiento
- Propuesta de valor: **"Nosotros nos ocupamos de lo digital para que vos tengas tiempo para tu negocio y tu vida."**
  Resuelve la aparente contradicción entre el discurso "cortala / soltá el celu" y vender servicios digitales. Debe aparecer explícita seguido.
- Ser "la agencia mendocina que habla claro": cercanía, respuesta rápida, sin vueltas.
- Servicios: redes, landing pages / webs institucionales, sistemas de gestión interna / automatización.
- Nichos fuertes sugeridos: gastronomía, vino y turismo, comercios de barrio, profesionales.

## Métricas y prueba social
- **No usar la cantidad de seguidores como prueba social** (ni en posts, propuestas, landing ni casos). Mostrar resultados reales de clientes.
- Medir rendimiento sobre la **audiencia real** (alcance, interacciones, mensajes, ventas), no sobre el total de seguidores.
- Crecimiento solo orgánico o con publicidad segmentada a Mendoza. Nunca comprar seguidores ni recomendarlo a clientes.

## Pilares de comunicación (respetar proporciones)
| Pilar | Qué es | % |
|---|---|---|
| Cultura "cortala" | Humor, temas sociales, celu vs. vida real | 30% |
| Educativo | Tips concretos y útiles para negocios, en tono "corta" | 30% |
| Pruebas | Casos con números reales, testimonios, detrás de escena, Mauro en cámara | 25% |
| Oferta | Qué hacemos, paquetes, cómo contratarnos | 15% |

## Tono verbal
- **Sí:** voseo argentino, frases cortas, humor local (mate, sobremesa, asado, vitel toné, miga), directo, humano. Hablar como persona, no como empresa.
- **Cuidar:** no ser moralista con el celular; preferir tercera persona o humor ("soltá el celu y mirá a la cara", no acusar).
- **Evitar:** "potenciamos", "soluciones integrales", "llevamos tu marca al siguiente nivel", palabras corporativas vacías.
- Cerrar con algo concreto: "Escribinos, la hacemos corta."
- Datos siempre con fuente real verificable; no inventar cifras ni lugares.

## El Punto (mascota)
- Globo de diálogo violeta con cara. Nació del "punto final" (claro, directo, sin vueltas); forma de charla porque todo empieza con una conversación; mendocino.
- Es **la firma de la marca** (el punto violeta del logo "magency●" y del lockup "corta●").
- Usarlo como anfitrión: presenta, señala, reacciona. No ponerlo en todos los posts.
- Expresiones: feliz = buenas noticias · guiño = tips · sorprendido (wow) = datos · "corta" (ojos entrecerrados) = cierre.
- Menos Punto y más resultados en propuestas a empresas / bodegas.
- Testimonios: videos para historia en `magency-brand/posts/testimonios/` (t.html + render.js), audio real con subtítulos sincronizados.
- Colocación en fotos: siempre apoyado con lógica física (sobre superficies, con sombra de contacto), nunca flotando ni "corrido".
- Código: `magency-brand/merch-punto/punto.js` → `punto(expr,{size,tilt,shadow,id})`.

## Identidad visual
- Colores: violeta **#6C4DF6** · lavanda **#B9A8FF** · lavanda claro **#EEE9FF** · tinta **#1F1A33** (solo para texto).
- **Fondos claros** (lavanda claro / blanco). Nada de fondos oscuros. **Sin rojo birome/fibra** ni notas en rojo (pedido de Mauro, 10/12/2026).
- **Poca tipografía**: una idea por pieza, sin títulos gigantes que compitan; dejar respirar.
- Tipografías: **Outfit 900** (títulos) · **Plus Jakarta Sans** (textos/etiquetas). Fuentes en `magency-brand/fonts/`.
- Lockup "corta": palabra + punto violeta tipo globito (`.dot`: border-radius 50% 50% 50% 0, rotate -8deg), pegado a la derecha sobre la línea base.
- **Fotos reales, nunca estética IA.** Mostrar Mendoza (Puente del Inca, Aconcagua, bodegas, plazas). Etiquetar ubicación solo si está verificada.
- Plantillas fijas por pilar para que el feed se reconozca.
- Calcos: sin marco blanco, máx. 7 cm; archivos para imprenta con **textos en curvas** (gs -dNoOutputFonts) y línea de corte en tinta plana "CutContour".

## Formatos habituales
- Posts/carruseles 1080×1350. Historias 1080×1920. Entregas en `entregas/` (no se versiona; mandar archivos al usuario).
