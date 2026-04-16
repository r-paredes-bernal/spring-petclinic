# Mini Dashboard

## Objetivo

El mini dashboard agrega una vista ejecutiva simple dentro de Spring PetClinic para mostrar
metricas generales de la clinica en una sola pantalla.

Esta funcionalidad fue pensada como un feature pequeno para demo:

- facil de explicar
- visible inmediatamente en la interfaz
- implementado con la arquitectura existente
- sin agregar dependencias frontend nuevas

## Ruta

La pantalla se expone en:

`/dashboard`

Tambien se agrego un acceso visible desde la barra de navegacion principal.

## Que muestra

El dashboard presenta cuatro contadores:

- total de owners
- total de pets
- total de vets
- total de visits

## Componentes principales

- [DashboardController.java](/c:/Users/r.paredes.bernal/github/spring-petclinic/src/main/java/org/springframework/samples/petclinic/system/DashboardController.java)
- [dashboard.html](/c:/Users/r.paredes.bernal/github/spring-petclinic/src/main/resources/templates/dashboard.html)
- [layout.html](/c:/Users/r.paredes.bernal/github/spring-petclinic/src/main/resources/templates/fragments/layout.html)
- [messages.properties](/c:/Users/r.paredes.bernal/github/spring-petclinic/src/main/resources/messages/messages.properties)
- [OwnerRepository.java](/c:/Users/r.paredes.bernal/github/spring-petclinic/src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java)
- [PetRepository.java](/c:/Users/r.paredes.bernal/github/spring-petclinic/src/main/java/org/springframework/samples/petclinic/owner/PetRepository.java)
- [VisitRepository.java](/c:/Users/r.paredes.bernal/github/spring-petclinic/src/main/java/org/springframework/samples/petclinic/owner/VisitRepository.java)
- [VetRepository.java](/c:/Users/r.paredes.bernal/github/spring-petclinic/src/main/java/org/springframework/samples/petclinic/vet/VetRepository.java)

## Flujo tecnico

1. El usuario entra a `/dashboard`.
2. `DashboardController` recibe la request.
3. El controller consulta los repositorios usando `count()`.
4. Los valores se agregan al `Model`.
5. Thymeleaf renderiza `dashboard.html`.
6. La vista muestra los contadores usando el layout compartido de la aplicacion.

## Decisiones de implementacion

- Se mantuvo renderizado server-side con Thymeleaf.
- Se reutilizo el layout existente de PetClinic.
- Se eligio una implementacion minima basada en conteos simples.
- No se agrego JavaScript complejo.
- No se hicieron refactors grandes fuera del alcance del feature.

## Como probarlo

1. Ejecutar la aplicacion.
2. Abrir `http://localhost:8080/dashboard`.
3. Verificar que aparezcan las cuatro tarjetas con contadores.
4. Confirmar que el enlace `Dashboard` sea visible en la navegacion principal.

## Prueba automatizada

Se agrego una prueba web para validar la ruta y los atributos del modelo:

- [DashboardControllerTests.java](/c:/Users/r.paredes.bernal/github/spring-petclinic/src/test/java/org/springframework/samples/petclinic/system/DashboardControllerTests.java)

## Posibles mejoras futuras

- agregar ultimas visitas
- agregar mascotas con mas visitas
- permitir filtros por fecha
- mostrar variaciones o tendencias simples
