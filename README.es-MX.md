# Frame & Pane

**Frame & Pane** es un add-on para Minecraft Bedrock con ventanas funcionales en **63 materiales**, marcos que se abren y paneles de cristal transparente o tintado que se pueden instalar, cambiar y retirar.

## Versiones disponibles

- **v2.0.0 — Compatibilidad:** conserva los 114 identificadores heredados de ventanas verticales de versiones anteriores. Utilízala en mundos existentes que todavía puedan contener esos bloques.
- **v2.0.1 — Optimizada:** elimina esos 114 identificadores heredados y el código dedicado a ellos. Utilízala en mundos nuevos o después de sustituir las ventanas verticales antiguas por las ventanas unificadas actuales.

**Aviso de migración:** no instales v2.0.1 en un mundo que aún tenga ventanas verticales heredadas. Primero instala v2.0.0, reemplaza los bloques antiguos, haz una copia de seguridad del mundo y después cambia a v2.0.1. Los jugadores nuevos pueden instalar v2.0.1 directamente.

## Características

- 240 definiciones de bloques en v2.0.0 y 126 en v2.0.1.
- Ventanas normales y seccionadas, con distribución vertical unificada.
- Emparejamiento horizontal automático y columnas verticales sincronizadas.
- Llave inglesa de cobre con modos automático, conectado sin transformación e independiente para ventanas seccionadas; las normales alternan entre automático e independiente.
- Cristal transparente y los 16 colores tintados; los paneles se instalan, reemplazan y retiran, con devolución de objetos en Supervivencia.
- 63 materiales, recetas de cortapiedra, detección de agua y colisiones revisadas.
- Siete idiomas: inglés estadounidense y británico, español mexicano y español, francés, alemán y portugués brasileño.

## Requisitos

Minecraft Bedrock Edition **1.26.70 o posterior**. Activa ambos paquetes incluidos. No requiere otros add-ons.

## Compilar y validar

```bash
python tools/validate.py
python tools/build.py
```

El script genera los paquetes v2.0.0 y v2.0.1.

## Créditos y licencia

Creado por **AresgettaYT**. Inspirado en el concepto de ventanas de [Aesthetic Windows](https://github.com/Alminoris/AestheticWindows), de Alminoris, publicado bajo CC0 1.0 Universal. Frame & Pane es una implementación independiente para Bedrock. Licencia MIT; consulta [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
