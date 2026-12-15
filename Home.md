# ISO2-2026 - Grupo 3C1.01 - Problema 2 (Gestión de Becas)

## Identificación de Parejas y Responsabilidades
* **Paso 1 (Implementación del programa - Rama `develop`):** Miguel Ángel Molina Soto e Iván Mozos Cabañas 
* **Paso 2 (Diseño de casos de prueba - Ejercicio teórico):** Rodrigo Nieto de la Mata y Javier Sánchez-Bermejo Raez 
* **Paso 3 (Implementación de pruebas JUnit y cobertura - Rama `hotfix`):** Carlos González Navarro y Álvaro García Alonso

## Documentación Teórica
* **Documento de diseño de casos de prueba (PDF):** [https://acrobat.adobe.com/id/urn:aaid:sc:DEU1:958aaded-495c-414f-a184-c7414d3496d8]

---

## Resultados de Ejecución de Pruebas (Maven Surefire)
Se han implementado y ejecutado **76 casos de prueba unitarios** mediante JUnit 5 cubriendo los criterios de *Each Use*, *Cobertura de Decisiones*, *Cobertura MC/DC* y pruebas unitarias adicionales de dominio y servicio, con **0 fallos y 0 errores** (100% de éxito).

![Informe Surefire](
<img width="1483" height="303" alt="image" src="https://github.com/user-attachments/assets/5b563676-d620-4637-82a8-3e53cce5f664" />
)

---

## Informe de Cobertura de Código (JaCoCo)
El análisis realizado con el plugin `jacoco-maven-plugin` supera ampliamente el umbral mínimo del 80% exigido para la certificación de testabilidad:

* **Cobertura de instrucciones:** 97% (837 de 856)
* **Cobertura de ramas (decisiones):** 93% (109 de 117)
* **Cobertura de líneas:** 99,4% (182 de 183)
* **Cobertura de métodos:** 100% (50 de 50)
* **Cobertura de clases:** 100% (14 de 14)

![Informe JaCoCo](
<img width="1140" height="153" alt="image" src="https://github.com/user-attachments/assets/8da913e7-1a03-4dc7-9871-4e07ca28aed4" />
)