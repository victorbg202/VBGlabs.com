---
title: "Matriz de permisos para agentes de IA: qué pueden leer, proponer o ejecutar"
description: "Una herramienta práctica para definir la autonomía de un agente de IA según los datos, las acciones, el riesgo, la aprobación humana y la trazabilidad."
slug: "matriz-permisos-agentes-ia-leer-proponer-ejecutar"
lang: "es"
translationGroup: "ai-agent-permissions-matrix-read-propose-act"
category: "Herramienta para agentes de IA"
date: 2026-12-11
relatedSlugs: ["agentes-ia-pymes-actuar-herramientas", "checklist-pruebas-asistente-ia-antes-produccion", "automatizar-buzon-compartido-ia-caso-practico", "alfabetizacion-ia-empresas-que-documentar", "matriz-revision-humana-automatizaciones-ia-bloquear-revisar-muestrear", "agente-gemini-google-workspace-business-pymes-revisar-activar"]
---

Un agente de IA no debería recibir un permiso genérico para «acceder a las herramientas». Hay que separar qué puede consultar, qué puede preparar, qué puede modificar y qué puede ejecutar ante terceros. Esta matriz define la autonomía acción por acción, combinando datos, impacto, aprobación humana, registro y recuperación. Una pyme puede utilizarla para diseñar un piloto, revisar una propuesta o limitar un agente que ya está en pruebas.

## Por qué un rol de usuario no es suficiente

Conectar un agente al correo, al calendario o a una aplicación de gestión no explica qué puede hacer allí. «Acceso al correo» puede significar leer una bandeja concreta, buscar cualquier mensaje, crear un borrador, enviarlo o eliminarlo. El riesgo cambia mucho de un paso al siguiente.

También conviene separar la capacidad del modelo del permiso real. El agente puede saber redactar una respuesta, pero eso no significa que deba poder enviarla. Puede detectar una fecha en un documento sin tener autorización para cambiar el calendario. La guía de [agentes de IA conectados a herramientas](/es/blog/agentes-ia-pymes-actuar-herramientas/) explica la arquitectura general; esta matriz la convierte en decisiones concretas.

## Los cinco niveles de autonomía

Asigna uno de estos niveles a cada acción del proceso. El mismo agente puede tener nivel 2 para el correo y nivel 0 para la facturación.

| Nivel | Qué hace el agente | Ejemplo | Control mínimo |
| --- | --- | --- | --- |
| **0. Sin acceso** | No recibe el dato ni puede invocar la herramienta | No ve nóminas ni credenciales | Separación técnica y prueba de denegación |
| **1. Consulta** | Lee fuentes autorizadas sin modificarlas | Busca una política interna | Filtro de fuentes, identidad y registro de consulta |
| **2. Propuesta** | Prepara una salida sin aplicarla | Redacta un correo o propone una cita | Evidencia visible y revisión humana |
| **3. Acción reversible** | Aplica cambios limitados que pueden deshacerse | Añade una etiqueta o crea una tarea | Límites, registro, aviso y opción de deshacer |
| **4. Acción con impacto externo** | Envía, confirma, publica o modifica datos sensibles | Envía un presupuesto o confirma una reserva | Aprobación explícita, validación fuera del modelo y recuperación |

El nivel 4 no equivale a «autonomía total». Indica que la acción tiene consecuencias externas o resulta difícil de revertir. En muchos procesos, la decisión adecuada será mantenerla siempre bajo aprobación humana.

## La matriz de permisos que debes completar

Crea una fila por acción, no una fila por aplicación. «Gmail» es demasiado amplio; «leer correos de soporte recibidos durante los últimos 30 días» sí se puede verificar.

| Campo | Pregunta que debes responder |
| --- | --- |
| **Acción exacta** | ¿Qué consulta, crea, modifica, envía o elimina? |
| **Datos y alcance** | ¿Qué carpetas, campos, fechas, clientes o documentos puede utilizar? |
| **Nivel** | ¿Es consulta, propuesta, acción reversible o acción externa? |
| **Condiciones** | ¿Cuándo está permitido y qué casos quedan excluidos? |
| **Aprobación** | ¿Quién revisa qué y con qué información visible? |
| **Validaciones** | ¿Qué comprobaciones exactas se realizan fuera del modelo? |
| **Límites** | ¿Cuántas acciones, qué importe, qué destinatarios o qué horario? |
| **Registro** | ¿Qué entrada, fuente, decisión, usuario y resultado se conservan? |
| **Recuperación** | ¿Cómo se detiene, deshace o deriva el caso? |

No agrupes acciones distintas en una sola fila. Leer un contacto y actualizarlo necesitan permisos, pruebas y mecanismos de recuperación diferentes.

## Cómo puntuar el riesgo antes de conceder autonomía

Valora cada acción de 0 a 2 en cinco dimensiones:

- **sensibilidad de los datos:** públicos, internos o personales/confidenciales;
- **alcance:** un caso, un conjunto limitado o un acceso amplio;
- **impacto externo:** ninguno, comunicación interna o efecto sobre clientes y proveedores;
- **reversibilidad:** fácil, parcial o difícil de deshacer;
- **detectabilidad:** el error se ve antes, poco después o puede quedar oculto.

No hace falta convertirlo en una fórmula universal. La puntuación ayuda a comparar acciones del mismo proceso y a localizar controles ausentes. Como criterio inicial:

- **0–2 puntos:** puede probarse en modo consulta, con registro;
- **3–5 puntos:** conviene trabajar en modo propuesta o con cambios reversibles;
- **6–8 puntos:** aprobación humana obligatoria y límites estrictos;
- **9–10 puntos:** rediseña la acción, reduce el alcance o déjala fuera del agente.

Una acción con datos especialmente sensibles o consecuencias legales puede exigir más control aunque la suma sea baja. La matriz facilita la conversación, pero no sustituye un análisis jurídico o de protección de datos.

## Ejemplo: agente de IA para un buzón compartido

Imaginemos un agente que ayuda a gestionar consultas comerciales. No necesita el mismo nivel en todo el flujo.

| Acción | Nivel inicial | Aprobación y límites |
| --- | --- | --- |
| Leer mensajes de `consultas@` | 1 | Solo mensajes nuevos; excluye carpetas personales |
| Clasificar motivo y urgencia | 2 | Muestra el texto que justifica la propuesta |
| Extraer nombre, empresa y necesidad | 2 | Campos editables y fuente visible |
| Crear una tarea en el CRM | 3 | Sin cambiar etapa ni valor; evita duplicados |
| Preparar una respuesta | 2 | Borrador con datos utilizados y avisos |
| Enviar la respuesta | 4 | Aprobación de una persona y destinatario confirmado |
| Eliminar o archivar el mensaje | 0 en el piloto | Fuera del alcance hasta validar el proceso |

Este diseño ya aporta valor: ordena la entrada y prepara trabajo sin convertir un error de clasificación en un correo enviado. El [caso práctico del buzón compartido](/es/blog/automatizar-buzon-compartido-ia-caso-practico/) muestra cómo combinar IA, reglas y revisión sin activar el envío automático.

## Cuatro controles que no debe asumir el mismo modelo

### 1. Identidad y alcance de los datos

El sistema debe filtrar las fuentes según el usuario y el caso antes de enviar contexto al modelo. No confíes en que una instrucción de texto impida acceder a una carpeta o a un cliente.

### 2. Argumentos de las herramientas

Valida destinatarios, identificadores, importes, formatos y límites mediante código o reglas deterministas. El agente puede proponer los valores; otra capa debe comprobar si son admisibles.

### 3. Aprobación de la acción exacta

La persona debe ver qué ocurrirá: destinatario, contenido, registro afectado y datos utilizados. Un botón genérico de «aprobar» sin esos detalles crea una falsa sensación de control.

### 4. Registro y parada

Conserva la entrada, las fuentes, la propuesta, las validaciones y el resultado. Define quién puede suspender credenciales o detener la cola. El [perfil de riesgos de IA generativa del NIST](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) recomienda documentar el uso, monitorizar los sistemas y disponer de procesos de respuesta ante incidentes. La [AEPD resume para asistentes y agentes](https://www.aepd.es/infografias/infografia-asistentes-agentes-ia.pdf) cinco preguntas útiles: qué pueden ver, recordar y hacer, dónde envían datos y si afectan a terceras personas.

## Cómo llevar la matriz a un piloto

1. Elige una sola familia de casos y describe el resultado útil.
2. Enumera todas las lecturas y acciones, incluidos errores, reintentos y derivaciones.
3. Asigna nivel, riesgo, límites y responsable a cada fila.
4. Empieza un nivel por debajo de lo que te gustaría automatizar.
5. Prepara casos normales, ambiguos, incompletos y maliciosos.
6. Mide correcciones, derivaciones, errores y tiempo de revisión.
7. Amplía un permiso solo cuando las pruebas justifiquen ese cambio concreto.

La [checklist de pruebas para asistentes de IA](/es/blog/checklist-pruebas-asistente-ia-antes-produccion/) ayuda a validar fuentes, permisos, abstención y recuperación. Documenta también responsables, herramientas y reglas internas con la guía de [alfabetización en IA para empresas](/es/blog/alfabetizacion-ia-empresas-que-documentar/).

Si quieres convertir esta matriz en un piloto con alcance, permisos y criterios de prueba, la [consultoría de IA](/es/consultoria/) de VBG Labs puede ayudarte a definirlo. Cuando las acciones ya están delimitadas, una [automatización con IA](/es/automatizaciones/) puede implementar credenciales mínimas, validaciones, aprobación humana, registros y mecanismos de parada desde el diseño.

