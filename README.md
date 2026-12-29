# AWS esencial: EC2, VPC, S3 y RDS

Trabajos de dos cursos de Coderhouse sobre Amazon Web Services, realizados en diciembre de 2026 por Juan Elías Rodríguez. Son **diseños documentados**: no se desplegaron recursos reales en una cuenta de AWS, y los documentos lo aclaran donde corresponde.

## Contenido

| Carpeta | Curso | Trabajos | Resultado de Ticher |
|---|---|---|---|
| `curso-1-ec2-vpc` | AWS esencial: EC2 y VPC en la nube | EC2 segura con rol IAM, VPC segmentada, arquitectura y observabilidad, entrega final | 99%, 96%, 84%, 87% |
| `curso-2-s3-rds` | AWS esencial: S3 y RDS | Propuesta S3, RDS frente a base autogestionada, volumen EBS, proyecto final | 92%, 96%, 97%, 97% |
| `certificados` | Certificados de los cursos | Certificados de ambos cursos agregados (EC2 y VPC; almacenamiento con S3 y RDS) | |

## Caso de estudio

Un sistema de facturación electrónica: red con VPC de dos subredes, servidor EC2 con rol IAM, base de datos en subred privada (RDS Multi-AZ) y facturas en PDF en S3 con ciclo de vida a Glacier.

## Qué aprendí

Direccionamiento CIDR, Security Groups (con estado) frente a NACL (sin estado), mínimo privilegio con roles IAM, VPC Flow Logs, clases de almacenamiento de S3 y políticas de bucket, responsabilidad compartida y Multi-AZ en RDS, y selección de volúmenes EBS (gp3).

Más detalle, límites y mejoras pendientes en [NOTAS.md](NOTAS.md).
