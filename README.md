# Kata-arquitecura

# Uso de Conexiones en Tiempo Real

## En progreso


## Contexto:
Los estudiantes-diplomáticos deben poder hacer videollamadas grupales, discursos en la asamblea y chats moderados.

## Desicion:
Utilizar WebRTC (o tecnología equivalente) para habilitar comunicación en tiempo real entre usuarios.

- Alternativas:
  
  * Usar únicamente streaming centralizado (problemas de latencia y escalabilidad).

  * Usar solo chat de texto (no cumple requisitos de videollamada).

## Consecuencias:

Baja latencia y comunicación directa, pero mayor complejidad en infraestructura de servidores de señalización y NAT traversal.

# Manejo de Roles (Moderador y Usuario)

## En Progreso

## Contexto:
Se requiere que moderadores puedan supervisar conversaciones, discursos y eventos de video para mantener orden y reglas.

## Desicion:
- Definir roles diferenciados (moderador, estudiante) con permisos distintos a nivel de sistema.

## Alternativas consideradas: 
- Un único rol de usuario con funciones adicionales según contexto (menos claro, riesgo de abuso).

## Consecuencias:
- Control granular y mayor seguridad, aunque implica lógica extra de autorización.

# Escalabilidad para 500 Usuarios por Evento

## Contexto: 
- Cada reunión del Mock UN soporta hasta 500 diplomáticos y 12 moderadores simultáneamente.

## Decisión: 
- Implementar arquitectura escalable basada en microservicios con balanceadores de carga para sesiones grandes.

## Alternativas consideradas: Arquitectura monolítica (menos flexible, riesgo de cuello de botella).



Consecuencias: Escalabilidad y resiliencia mejoradas, pero mayor complejidad de despliegue y orquestación.
