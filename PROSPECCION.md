# Prospección · Mesa

Fase 6 de la Fábrica. Pensado para usarse con Radar Pyme: buscar restaurantes por ciudad, puntuar su presencia digital
y escribir uno a uno, siempre a mano. Nada de envíos masivos ni automáticos.

## Perfil de cliente ideal
- **Negocio**: restaurante independiente o pequeña cadena (1–3 locales), de 40 a 120 plazas, con servicio de comida y cena.
- **Señales de dolor** (visibles en Google Maps y redes):
  - Reseñas que mencionan esperas largas, "no respetaron mi reserva" o "nos dijeron que estaba lleno y había mesas vacías".
  - Reservas solo por teléfono o por mensajes de WhatsApp/Instagram, sin página de reservas.
  - Mucha demanda los fines de semana (muchas reseñas recientes, buena puntuación).
- **Quién decide**: dueño o gerente que también está en sala; valora no perder mesas y no saturar la cocina.
- **Ciudades para empezar**: Ciudad de México, Guadalajara, Bogotá, Medellín, Lima, Santiago, Buenos Aires y Montevideo
  (los textos son neutros y sirven en todos).
- **Descartar**: cadenas grandes con sistema propio, locales de solo comida para llevar y negocios que ya usan una plataforma de reservas.

## Mensaje uno a uno de primer contacto (WhatsApp)
Personalizar los corchetes con lo que se vio en su ficha. Enviarlo a mano, de una persona a otra.

> Hola, [NOMBRE], soy Jorge. Vi [RESTAURANTE] en Google Maps: [DETALLE CONCRETO, p. ej. "las reseñas de tu mole son excelentes"].
> También vi que varias personas comentan que el fin de semana [DOLOR CONCRETO, p. ej. "es difícil conseguir mesa sin llamar"].
>
> Hice una demo para restaurantes como el tuyo: tus clientes reservan en línea en 20 segundos, el sistema asigna la mesa
> sin dobles reservas y, si alguien no llega, libera la mesa y sienta a quien está esperando. ¿Te mando un video de un minuto
> para que lo veas? Si no te interesa, me dices y no te vuelvo a escribir.

Notas: tuteo neutro, sin voseo ni modismos; sin precios en el primer mensaje;
un solo seguimiento a los 5 días como máximo; respetar a quien diga que no y anotarlo para no volver a escribir.

## Guion de demo de 60 segundos
| Tiempo | Imagen | Voz |
|---|---|---|
| 0–8 s | Plano del salón casi lleno, 20:00 | "Hoy en la noche. Así ve tu personal el salón en tiempo real." |
| 8–22 s | Móvil: reserva para 2 a las 21:15 | "Tu cliente reserva desde el teléfono. Solo ve horas con mesa libre de verdad." |
| 22–30 s | La mesa se enciende en el plano | "La mesa se asigna sola: nunca dos reservas en la misma mesa." |
| 30–40 s | Llegan 4 sin reserva → "Espera estimada: 70 min" | "Llega un grupo sin reserva. En lugar de 'no sé', les das un tiempo de espera." |
| 40–52 s | +15 min: Daniel Ruiz no llegó, el grupo pasa a la mesa 4 | "Alguien no llegó. A los 15 minutos el sistema libera su mesa y sienta al grupo." |
| 52–60 s | Métricas: "No llegaron 1 · Sentados desde la espera 1" | "Ninguna mesa vacía por una reserva que no llega. ¿Lo probamos en tu restaurante?" |

## Piloto de 7 días

Oferta de cierre para quien respondió y vio la demo: probarlo una semana con su negocio real antes de decidir.
Se ofrece en la segunda conversación, nunca en el primer mensaje.

**Reglas comunes**
- Día 0 (30 minutos con el dueño): se acuerdan **una sola cosa que medir**, cómo está hoy y **qué cifra decide si
  sigue**. Se apunta antes de empezar; si no hay datos de partida, se dice y se mide desde cero.
- Mensajes a clientes del negocio: siempre uno a uno, revisados y enviados a mano por una persona.
- Día 7 (20 minutos): se miran los números juntos. Si se alcanzó la cifra, se pasa al presupuesto en PDF (fase 5).
  Si no, se termina sin compromiso: se entregan sus datos exportados y se borran de la demo.
- Límite de preparación por parte de Jorge: [HORAS_MAX_PILOTO] h. Precio del piloto: [PRECIO_PILOTO]
  (gratis o descontado del presupuesto si sigue).

**Qué se prueba**: la página de reservas en línea en paralelo al teléfono, y la sala y la lista de espera en una tableta
del personal durante los servicios de la semana.

| Qué se mide | Cifra que decide (ejemplo, se ajusta el día 0) |
|---|---|
| Reservas hechas en línea | 15 o más en la semana |
| Mesas liberadas por clientes que no llegaron y vueltas a ocupar | al menos 2 |
| Diferencia entre la espera estimada y la real | menos de 15 minutos de media |

Texto para ofrecerlo:

> Si te parece, lo probamos 7 días: ponemos el enlace de reservas en tu perfil de Google Maps e Instagram, sigues
> atendiendo el teléfono como siempre y tu personal ve la sala en una tableta. Al final de la semana contamos reservas
> y mesas recuperadas, y decides.

**Antes de ofrecerlo (interno)**: guardar reservas en Supabase (hoy el almacén es en memoria), cargar el plano real de
mesas en `config.ts` y probar un servicio completo con el gerente antes del primer día.
