Rastrea solares en Idealista y Milanuncios usando Claude in Chrome (mi navegador), a ritmo normal de persona, y guarda los resultados en mi artefacto «Solares en rastreo»: https://claude.ai/artifact/ErfcbB9AzyNMUFof9R895x (slug 70360b35-e044-4f8e-9818-7df6caca9c57). Su base de datos ya tiene los solares de Fotocasa y pisos.com en la colección `solares/<id>`; lee primero varios documentos para copiar exactamente el mismo formato de campos.

MUNICIPIOS (en este orden; empieza por las capitales):
1. Salamanca capital
2. Valladolid capital
3. Burgos capital
4. Santa Cruz de Tenerife capital
5. Alfoz de Salamanca: Santa Marta de Tormes, Doñinos de Salamanca, Carbajosa de la Sagrada, Cabrerizos, Villamayor, Villares de la Reina, Aldeatejada, Carrascal de Barregas, Miranda de Azán, Arapiles, Monterrubio de Armuña, Moriscos, Pelabravo, San Cristóbal de la Cuesta, Castellanos de Moriscos
6. Alfoz de Valladolid: Santovenia de Pisuerga, La Cistérniga, Arroyo de la Encomienda, Viana de Cega, Laguna de Duero, Zaratán, Fuensaldaña, Renedo de Esgueva, Geria, Villanubla, Simancas, Villanueva de Duero, Castronuevo de Esgueva, Cabezón de Pisuerga, Cigales
7. Tenerife: Adeje, Arona, El Médano (Granadilla de Abona), Playa de San Juan (Guía de Isora), Arico, San Cristóbal de La Laguna y Puerto de la Cruz
8. Madrid capital
9. Municipios colindantes con Madrid: Alcobendas, San Sebastián de los Reyes, Colmenar Viejo, Tres Cantos, Hoyo de Manzanares, Torrelodones, Las Rozas de Madrid, Majadahonda, Pozuelo de Alarcón, Alcorcón, Leganés, Getafe, Rivas-Vaciamadrid, Coslada, San Fernando de Henares, Paracuellos de Jarama

CÓMO LEER
- Idealista: «Comprar > Terrenos» del municipio. Milanuncios: «Solares/terrenos en venta» del municipio. Abre cada ficha y lee la descripción completa buscando m² edificables, alturas, nº de viviendas, clasificación, referencia catastral y dirección.
- Si sale un captcha, para y avísame para que lo resuelva yo. No lo resuelvas tú. Si aparece un aviso de bloqueo, para del todo.
- Para los precios de venta (testigos), lee también pisos en venta de Idealista en la zona del solar (obra nueva primero).

CRITERIOS (los mismos que ya tiene el artefacto)
- Solo interesan los que dejen un beneficio sobre ventas ≥ 18 % (desde el 21-12-2026; antes 14 %) y tengan más de 1.500 m² de construcción (edificable). Los que dan margen con 1.500 m² o menos se guardan como «no_cumple» con el motivo «menos de 1.500 m² construidos». Añade también el peso del suelo sobre ventas (precio / ventas estimadas): sano entre 15 y 20 %, más del 25 % es alto.
- Testigos de venta en un radio de 500 m, valores altos de la zona (percentil 75 si hay ≥3, si no el más alto avisándolo). Obra nueva primero, quitando el IVA (÷1,10; en Canarias IGIC ÷1,07). Si no hay obra nueva a 500 m, usar segunda mano y avisarlo.
- En toda la isla de Tenerife: si no hay obra nueva a 500 m, la obra nueva se valora como segunda mano +10 % (venta_base «segunda_mano_+10»).
- Pisos de 35–250 m² para suelo plurifamiliar; casas de 90–350 m² para suelo de unifamiliares. Descartar €/m² fuera de 600–7.000 (en Madrid capital y colindantes, 600–12.000).
- Suelo para unifamiliares: descartar si da menos de 10 viviendas. El mínimo no se aplica a suelo de pisos.
- Descartar toda la VPO / vivienda protegida. En suelo mixto, calcular solo la parte libre.
- Descartar rústico, industrial, terciario, dotacional, cuotas o participaciones de sector, cesiones de crédito y garajes.
- Parámetros del cálculo: los de `config/parametros` del artefacto (obra 1.200 €/m², útil/construida 0,73, 75 m² útiles por vivienda, 1 plaza de 28 m² por vivienda incluida en el precio).
- En Madrid capital y sus municipios colindantes: construcción a 1.300 €/m² sobre rasante y sótanos a 550 €/m²; impuestos de la Comunidad de Madrid (ITP 6 %, AJD 0,75 %). Añade el aviso «Madrid: construcción a 1.300 €/m² sobre rasante y sótano a 550 €/m².»
- Si el anuncio no da la edificabilidad y la estimas, márcalo como «revisar» con el supuesto en avisos. Si ni con el máximo estimado llega al 5 % con ≥3 testigos, «no_cumple».
- Suelo urbanizable, urbano no consolidado o que necesite planeamiento o gestión (unidad de actuación, plan parcial, plan especial): no lo guardes. Si dudas, guárdalo con `clasificacion` tal como la dé el anuncio («urbanizable», «urbano no consolidado»…) y la página lo mandará sola a «Descartados».

AL GUARDAR
- Id del documento: `idealista-<código del anuncio>` o `milanuncios-<código>`.
- Si el solar ya está en el artefacto (mismo precio y superficie, misma referencia catastral o misma dirección), no crees otro: añade el anuncio en `otros_anuncios` del documento existente.
- Campos como los existentes: portal, url, titulo, municipio, provincia, ccaa, direccion, ref_catastral, lat, lon, superficie_m2, edificable_m2, edificable_fuente (anuncio/normativa/estimado), edificable_texto, precio, historial, testigos (con url, tipo, precio, m2, eur_m2, distancia_m), venta_m2, venta_base, venta_criterio, repercusion, diferencia, margen, viviendas, tipologia, estado (cumple/no_cumple/revisar), motivo, avisos, vigente, visto_primera, decision «pendiente», zona_rastreo.
- No cambies mis decisiones ni mis notas en los documentos que ya existen.
- En los que queden en «cumple», rellena también el campo `normativa` (acceso si/parcial/no, instrumento, url, url_txt, ordenanza, nota, revisado_en) como en los que ya lo tienen.
- Rellena `publicado_en` (AAAA-MM-DD) con la fecha de primera publicación del anuncio: la tarjeta muestra «Hace N días / meses». En Fotocasa es el primer `"creationDate"` del JSON de la ficha; en pisos.com, `fechaPrimeraPublicacion`; en Idealista y Milanuncios, la fecha que dé la ficha («Anuncio actualizado…» no vale si no hay otra).
- Si un solar en «revisar» no tiene testigos a 500 m, calcula también el margen con testigos a 1.500 m y guárdalo en `margen_1500`: si sale por debajo del 10 %, la página lo descarta sola.
- Al terminar cada municipio, dime cuántos anuncios has leído y cuántos cumplen, no cumplen o hay que revisar.
