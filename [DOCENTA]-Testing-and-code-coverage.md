# ¡Bienvenido a la Wiki de Docenta!

Aquí encontrarás diferentes secciones donde se documentan funcionalidades, pruebas y cobertura de código.

## Testing

Las pruebas realizadas sobre el código se han llevado a cabo a través de la herramienta [Cypress](https://www.cypress.io/). Se han realizado una serie de pruebas E2E (End to End) sobre las difierentes páginas o funcionalidades por separado, y finalmente, se han integrado todas mediante una prueba final en el fichero [_[FINAL] IntegrationTest.cy.js_](https://github.com/GPS-2022-Docenta/Docenta/blob/master/cypress/e2e/%5BFINAL%5D%20IntegrationTest.cy.js).

Código del test de integración final:

![Final Integration Test E2E](https://github.com/GPS-2022-Docenta/Docenta/blob/master/src/images/testing/e2e_final_test.png)

Donde el resultado de salida en Cypress es el siguitente:

![Output Cypress E2E Final](https://github.com/GPS-2022-Docenta/Docenta/blob/master/src/images/testing/testing_output_docenta.png)

Tal y como se observa en la figura superior, pasan 28 de 29, donde el único que falla es el test sobre el [catálogo](https://github.com/GPS-2022-Docenta/Docenta/blob/master/cypress/e2e/CatalogPage.cy.js) debido a que el tiempo de respuesta (_pageLoadTimeout_) tras acceder al enlace externo del curso es demasiado alto y Cypress no procesa la respuesta correctamente a pesar de abrir el enlace externo en una nueva pestaña como se debe, ergo da por fallado el test.

## Cobertura de códgio (code coverage)

Para obtener un reporte del código probado y la cobertura total del test final de integración mencionado previamente en la sección superior, se ha recurrido al plugin [**Code Coverage**](https://github.com/cypress-io/code-coverage) de Cypress, el cual permite realizar un informe en formato de fichero [`intex.html`](https://htmlpreview.github.io/?https://github.com/GPS-2022-Docenta/Docenta/blob/master/coverage/lcov-report/index.html), el cual puede ser abierto en un navegador externo.

![Testing Report Index](https://github.com/GPS-2022-Docenta/Docenta/blob/master/src/images/testing/testing_report_index.png)

