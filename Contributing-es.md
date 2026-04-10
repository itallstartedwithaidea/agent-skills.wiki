[English](Contributing) | [Français](Contributing-fr) | **[Español](Contributing-es)** | [中文](Contributing-zh) | [Nederlands](Contributing-nl) | [Русский](Contributing-ru) | [한국어](Contributing-ko)

---

# Contribuir a Agent Skills™

¡Gracias por tu interés en Agent Skills™! Esta guía explica cómo contribuir al proyecto, ya sea añadiendo habilidades, corrigiendo errores o mejorando la documentación.

## Código de Conducta

Este proyecto se adhiere al [Contributor Covenant](https://www.contributor-covenant.org/). Al participar, te comprometes a mantener un entorno acogedor, inclusivo y respetuoso para todos.

## Cómo Contribuir

### Reportar un Bug

1. Verifica que el bug no haya sido reportado en los [Issues](https://github.com/itallstartedwithaidea/agent-skills/issues)
2. Crea un nuevo issue con la plantilla «Bug Report»
3. Incluye: pasos de reproducción, comportamiento esperado vs observado, entorno

### Proponer una Funcionalidad

1. Abre un issue con la plantilla «Feature Request»
2. Describe el caso de uso y el valor añadido
3. Espera la validación de la comunidad antes de comenzar el desarrollo

### Añadir una Habilidad

¡Esta es la contribución más valiosa! Sigue estos pasos:

1. **Haz fork** del repositorio y crea una rama: `git checkout -b skill/nombre-de-la-habilidad`
2. **Crea** el directorio de la habilidad en `skills/<categoria>/<nombre>/`
3. **Redacta** el archivo `SKILL.md` siguiendo la [especificación del formato](Architecture-es#skill-format-specification)
4. **Añade** tests en `tests/skills/<nombre>.test.ts`
5. **Envía** un Pull Request

### Estructura de una Habilidad

```
skills/google-ads/mi-habilidad/
├── SKILL.md          # Definición principal
├── examples/         # Ejemplos de uso
│   ├── input.md
│   └── output.md
└── tests/            # Tests de validación
    └── skill.test.ts
```

## Estándares de Calidad

Cada habilidad debe cumplir estos criterios:

| Criterio | Requisito |
|---|---|
| **Instrucciones** | Claras, detalladas, paso a paso |
| **Ejemplos** | Al menos 2 ejemplos de entrada/salida |
| **Barreras** | Límites y casos de error documentados |
| **Tests** | Tests automatizados que pasen |
| **Documentación** | SKILL.md completo y bien formateado |

## Proceso de Revisión

1. Los mantenedores verifican la conformidad con el formato
2. El motor de auditoría evalúa la calidad de la habilidad
3. La comunidad proporciona comentarios en el Pull Request
4. Tras la aprobación, la habilidad se fusiona en `main`

## Desarrollo Local

```bash
# Clonar tu fork
git clone https://github.com/<tu-usuario>/agent-skills.git
cd agent-skills

# Instalar dependencias
npm install

# Ejecutar tests
npm test

# Ejecutar auditoría sobre una habilidad
npm run audit -- --skill=mi-habilidad

# Iniciar en modo desarrollo
npm run dev
```

## ¿Preguntas?

- Abre una [Discusión](https://github.com/itallstartedwithaidea/agent-skills/discussions)
- Consulta las [Preguntas Frecuentes](FAQ-es)
- Únete a la comunidad en Discord

---

*Volver al [Inicio](Home-es) | Impulsado por [googleadsagent.ai™](https://googleadsagent.ai)*
