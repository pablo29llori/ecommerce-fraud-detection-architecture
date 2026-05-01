# 🛡️ Plataforma de Detección de Fraude en e-Commerce

> Diseño de arquitectura Big Data end-to-end para detección de fraude en tiempo real.  
> Proyecto académico · Computación en Sistemas Distribuidos · Máster en Big Data · Universidad Europea (2026)

![Stack](https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![Stack](https://img.shields.io/badge/Apache_Spark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![Stack](https://img.shields.io/badge/Apache_Flink-E6526F?style=flat&logo=apacheflink&logoColor=white)
![Stack](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Stack](https://img.shields.io/badge/Neo4j-008CC1?style=flat&logo=neo4j&logoColor=white)
![Stack](https://img.shields.io/badge/AWS_S3-569A31?style=flat&logo=amazons3&logoColor=white)
![Stack](https://img.shields.io/badge/GDPR-compliant-blue?style=flat)

---

## 📋 Descripción

Una empresa global de e-commerce (**BuyNowCryLater / BNCL**) necesita un sistema capaz de evaluar el riesgo de fraude en cada intento de pago **en tiempo real**, procesando millones de transacciones diarias sin comprometer la experiencia de compra del usuario.

Este proyecto propone el diseño completo de una **arquitectura Lambda distribuida**, que combina procesamiento en streaming para decisiones instantáneas con procesamiento batch para el reentrenamiento continuo del modelo de Machine Learning.

---

## 🎯 Objetivos

- Emitir un veredicto de fraude (ACCEPT / DENY / CHALLENGE) en milisegundos.
- Procesar millones de transacciones diarias sin cuellos de botella.
- Garantizar disponibilidad continua del servicio de pagos (modelo AP del teorema CAP).
- Cumplir estrictamente con el **GDPR** en el tratamiento de datos financieros y personales.

---

## 🏗️ Arquitectura

El diseño se estructura en cinco capas funcionales siguiendo el patrón **Arquitectura Lambda**:

| Capa | Tecnología | Función |
|---|---|---|
| Ingesta | Apache Kafka | Absorción de eventos en tiempo real con durabilidad y orden garantizados |
| Almacenamiento frío | Amazon S3 | Data Lake con histórico transaccional en formato Parquet |
| Almacenamiento en memoria | Redis | Perfiles de usuario en RAM para inferencia de baja latencia |
| Almacenamiento de grafos | Neo4j | Detección de redes organizadas de fraude |
| Procesamiento streaming | Apache Flink | Speed Layer: actualización de perfiles en tiempo real |
| Procesamiento batch | Apache Spark | Batch Layer: reentrenamiento del modelo ML y análisis de grafos |
| Consumo | API REST | Único punto de contacto: enriquecimiento + inferencia + decisión |

### Diagrama de flujo

![Diagrama de arquitectura](diagrama_arquitectura.jpeg)

El ciclo de vida del dato se divide en dos vías paralelas cuando el usuario hace clic en *Pagar*:

- **Vía síncrona (decisión):** API → Redis → Neo4j (si supera umbral) → modelo ML → veredicto en milisegundos.
- **Vía asíncrona (aprendizaje):** evento → Kafka → Flink (actualiza Redis) + S3 → Spark (reentrena modelo y actualiza Neo4j).

---

## 🔍 Decisiones técnicas clave

**¿Por qué Arquitectura Lambda?**  
La coexistencia de un flujo transaccional vivo y una carga histórica masiva exige desacoplar la velocidad de decisión del volumen de aprendizaje. La Speed Layer decide; la Batch Layer aprende.

**¿Por qué modelo AP (teorema CAP)?**  
BNCL no puede permitirse rechazar pagos por problemas de red interna. Se prioriza disponibilidad y tolerancia a particiones, aceptando consistencia eventual en los reportes analíticos.

**¿Por qué tres bases de datos distintas?**  
Cada tipo de acceso tiene requisitos radicalmente distintos: Redis para latencia de microsegundos, Neo4j para traversal de grafos relacionales, S3 para volumen masivo a bajo coste.

**¿Por qué Kafka como capa de ingesta?**  
Desacopla la plataforma BNCL de los motores de análisis, absorbe picos de tráfico, garantiza orden por User ID (clave para detectar secuencias sospechosas) y ofrece durabilidad con replicación ×3.

---

## 🔒 Seguridad y GDPR

- **Cifrado en tránsito y en reposo:** TLS en todas las comunicaciones, datos almacenados cifrados.
- **Minimización y tokenización:** los datos sensibles (número de tarjeta) se sustituyen por tokens antes de ser procesados. Los modelos nunca ven información real.
- **Derecho al olvido:** eliminación inmediata de Redis y Neo4j, anonimización programada en S3.
- **Trazabilidad de decisiones automatizadas:** cada denegación registra la probabilidad de fraude y las variables de riesgo para permitir revisión manual si el cliente lo solicita.
- **Soberanía del dato:** infraestructura desplegada exclusivamente en centros de datos dentro de la Unión Europea.

---

## 🔁 Resiliencia y alta disponibilidad

| Componente | Estrategia |
|---|---|
| Kafka | Replicación ×3 en distintos servidores |
| Redis | Modo activo-pasivo con failover automático |
| Flink | Checkpointing periódico con recuperación automática |
| API | Escalado horizontal con múltiples instancias |
| Fallback general | Si las BBDD no responden, se permite la compra y se marca para revisión manual |

---

## 💰 Optimización de costes

- **Escalado automático:** Kafka y Flink ajustan su tamaño al tráfico real, evitando sobrecostes en horas de baja actividad.
- **Instancias spot:** el procesamiento batch con Spark se ejecuta en ventanas periódicas usando capacidad sobrante de la nube, con ahorros de hasta el **90%** respecto al precio estándar.
- **Gestión del ciclo de vida del dato:** TTL de 30 días en Redis; los datos históricos se archivan en S3 a coste mínimo.

---

## 👥 Autores

- **Alberto Bohórquez Gavira**
- **Pablo Llorián González**

---

## 📄 Licencia

Proyecto académico. Sin licencia de uso comercial.
