# Notas de los cursos AWS

## Curso 1: AWS esencial: EC2 y VPC en la nube

| Trabajo | Nota |
|---|---|
| Pre-entrega: instancia EC2 segura con rol IAM | 99% |
| Checkpoint 2: VPC segmentada con seguridad de tráfico | 96% |
| Checkpoint 3: documentación operativa (Flow Logs) | 84% |
| Entrega final: arquitectura VPC profesional con EC2 | 87% |

**Aprendizajes:** diseñar una VPC con subred pública y privada, rutas, Internet Gateway, Security Groups y NACL; usar roles IAM en lugar de llaves permanentes; interpretar registros de VPC Flow Logs.

**Límite reconocido:** los registros de Flow Logs de los checkpoints 3 y final son ejemplos ilustrativos, marcados como tales en los documentos, porque no se desplegó una cuenta real. Ticher pidió en ambos casos evidencia real de CloudWatch. Mejora pendiente: levantar la VPC en una cuenta propia y capturar los registros reales.

## Curso 2: AWS esencial: S3 y RDS

| Trabajo | Nota |
|---|---|
| Pre-entrega 1: propuesta técnica de Amazon S3 | 92% |
| Pre-entrega 2: RDS frente a una base autogestionada | 96% |
| Pre-entrega 3: selección y optimización de un volumen EBS | 97% |
| Proyecto final: arquitectura de almacenamiento consolidada | 97% |

**Aprendizajes:** prefijos y ciclo de vida en S3, políticas de bucket de solo lectura, Multi-AZ frente a backups en RDS, y dimensionamiento de gp3 según IOPS y rendimiento realmente necesarios.

**Límite:** diseño conceptual; las cifras de tamaño de archivo y de carga son estimaciones.

## Uso de IA

Los documentos se elaboraron con ayuda de Claude (Anthropic): redacción, diagramas y verificación de la política JSON. Las decisiones de diseño y los resultados fueron revisados y presentados por mí.
