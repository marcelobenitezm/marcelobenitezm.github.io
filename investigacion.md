---
title: Investigación
ref: research
permalink: /investigacion/
description: Tesis de magíster sobre estimación bayesiana de inventario en los Programas Alimentarios del Ministerio de Salud de Chile.
---
## Tesis de magíster

### Estimación y monitoreo bayesiano del inventario disponible bajo registros imperfectos: aplicación a los Programas Alimentarios del Ministerio de Salud de Chile

<p class="meta">Tesis de Magíster en Gestión de Operaciones y memoria de Ingeniería Civil Industrial | Universidad de Chile, 2026<br>
Profesor guía: Marcelo Olivares Acuña | Comisión: Rafael Epstein Numhauser y Cristian Cofré Sasso</p>

[Ver la tesis en el sitio del Magíster en Gestión de Operaciones](https://www.mgo.uchile.cl/tesis/)

{% comment %}[COMPLETAR: reemplazar por el enlace al repositorio de la Biblioteca de la U. de Chile]{% endcomment %}

**Contexto.** Los Programas Alimentarios del Ministerio de Salud (MINSAL) aseguran requerimientos nutricionales de la población materno-infantil y de las personas mayores. En 2024 atendieron del orden de 1,6 millones de beneficiarios. En la red conviven registros manuales y digitales poco integrados, y flujos no observados, como mermas o traspasos, generan errores en el registro de inventario. Eso dificulta evaluar la gestión de inventario y anticipar quiebres de stock.

**Qué hice.**

- Modelé el registro de inventario como una red bayesiana dinámica, estimada con el algoritmo Expectation–Maximization, y validé su desempeño frente a escenarios alternativos.
- Con el modelo, medí indicadores logísticos comparables entre establecimientos: nivel de servicio, *fill rate*, rotación, excedente de inventario y probabilidad de quiebre de stock.
- Desarrollé un estudio econométrico para identificar qué factores se asocian a diferencias sistemáticas en eficiencia y servicio.

**Hallazgos.**

- El nivel de servicio se explica principalmente por la cobertura (días de inventario) y, en segundo orden, por las decisiones de reposición y el excedente de inventario.
- La rotación es especialmente sensible a fricciones territoriales y climáticas.
- La frontera entre eficiencia y servicio muestra rendimientos marginales decrecientes: conviene llevar las zonas de baja cobertura a rangos intermedios antes que perseguir niveles cercanos al 100 %.
- El diagnóstico identificó una oportunidad de mejorar en 3 % el nivel de servicio de la entrega de leche Purita en la Región Metropolitana.

**Cuánto inventario cuesta cada punto de servicio.** La curva muestra el *fill rate* (la proporción de la demanda que se logra atender) que se espera en un establecimiento según cuántos días de inventario mantiene respecto de su nivel habitual. Subir de 90 % a 95 % exige multiplicar la cobertura por 1,77; ganar los tres puntos siguientes, de 95 % a 98 %, exige multiplicarla otra vez por 1,85. Cada punto adicional de servicio cuesta más inventario: por eso conviene priorizar a los establecimientos con baja cobertura antes que perseguir niveles cercanos al 100 %.

<figure class="chart">
  <a href="{{ '/assets/img/tesis/curva-respuesta-es.svg' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/img/tesis/curva-respuesta-es.svg' | relative_url }}" alt="Gráfico de línea: el fill rate esperado sube rápido de 90 % a 95 % al aumentar los días de inventario y luego se aplana cerca del 100 %. Pasar de 90 % a 95 % requiere 1,77 veces más días de inventario, y pasar de 95 % a 98 %, 1,85 veces más." width="720" height="430" loading="lazy"></a>
  <figcaption>Curva de respuesta estimada del <em>fill rate</em> ante cambios en los días de inventario, con su intervalo de confianza, para un establecimiento de referencia (un CESFAM de la Región Metropolitana). Adaptado de la Figura 5.20 de la tesis.</figcaption>
</figure>

**Implicancias.** Fortalecer la gobernanza de datos y la integración de sistemas entre MINSAL y CENABAST, y diseñar políticas de inventario diferenciadas por territorio.

## Asistencia de investigación

### Ciencia de datos aplicada a distritos electorales

<p class="meta">Departamento de Ingeniería Industrial, Universidad de Chile | 2023<br>
Guiado por el profesor Charles Thraves (Profesor Asistente, Universidad de Chile; Ph.D. in Operations Research, MIT)</p>

Contribuí a un proyecto de ciencia de datos que aplicó técnicas de *deep learning* para estudiar fenómenos de manipulación de distritos electorales, identificando patrones y distribuciones de votación en las comunas de Chile.

{% comment %}[COMPLETAR: enlace a publicación, si existe]{% endcomment %}
