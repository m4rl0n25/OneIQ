# Arquitectura del Levantamiento de Información - OneIQ

A continuación se presenta el mapa conceptual del flujo de trabajo y arquitectura que se utilizará para el análisis de los 14 servidores:

```mermaid
graph TD
    A[OneIQ: Solución de Levantamiento e Inteligencia] -->|Objetivo del Proyecto| B(Migración y Cambio de 14 Servidores)

    A -->|Se compone de| C[3 Componentes Core]
    A -->|Garantiza| D[Seguridad de Nivel Empresarial]
    A -->|Entrega al Cliente| E[Beneficios Estratégicos]

    C --> C1(OneIQ Pulse)
    C1 -->|Es| C1_1(Conector SIN AGENTES / Agentless)
    C1 -->|Usa| C1_2(Credenciales de Solo Lectura)
    
    C --> C2(OneIQ Central)
    C2 -->|Es| C2_1(Almacén de Datos seguro en Azure)
    
    C --> C3(OneIQ Portal)
    C3 -->|Ofrece| C3_1(Consola Web y Espacios Colaborativos)

    D --> D1(Certificación ISO/IEC 27001)
    D --> D2(Cifrado Local AES-256)
    D2 -->|Asegura| D2_1(Contraseñas nunca se exponen)
    D --> D3(Control de Visibilidad)
    D3 -->|Permite| D3_1(Anonimizar IPs y Nombres de Host)
    D --> D4(Cifrado en Tránsito HTTPS y Reposo Azure)

    E --> E1(Inventario Automatizado)
    E1 -->|Evita| E1_1(Errores y recolección manual)
    
    E --> E2(Mapeo de Dependencias)
    E2 -->|Analiza| E2_1(Flujos de Red: NetFlow / IPFIX)
    E2_1 -->|Previene| E2_2(Cortes de comunicación al migrar)
    
    E --> E3(Dimensionamiento Correcto / Right-Sizing)
    E3 -->|Mide| E3_1(Uso real de CPU, Memoria y Disco)
    E3_1 -->|Optimiza| E3_2(Inversión en los nuevos servidores)
