# Mermaid rendering issues (Markdown + GitHub)

## 1. Contexto

Durante la documentación de la arquitectura se decidió utilizar Mermaid para mantener los diagramas versionados como código (Docs-as-Code).

---

## 2. Síntoma 

El diagrama Mermaid renderizaba correctamente en Mermaid Live Editor, pero fallaba en:

- VS Code Markdown Preview
- GitHub repository preview

Mostrando errores de parseo.

---

## 3. Ejemplo de error

**_Error: Parse error on line X:_**
**_Expecting 'SEMI', 'NEWLINE', 'EOF', ..._**

---

## 4. Causa raíz 

Mermaid presenta diferencias de comportamiento según el renderer utilizado.

Problemas comunes:

- Comentarios inline dentro del bloque Mermaid
- Caracteres especiales no soportados
- Diferencias entre Mermaid Live Editor y GitHub renderer


---

## 5. Resolución

- Reducir el diagrama a sintaxis mínima válida
- Probar siempre en `GitHub` antes de darlo por cerrado
- Evitar comentarios inline dentro del bloque Mermaid
- Separar explicación textual del diagrama

---

## 6. Ejemplo

### ❌ Incorrecto

```mermaid
graph TD
A --> B %% comentario rompe render
```

### ✅ Correcto

```mermaid
graph TD
A --> B 

```
----
## 7. Buenas prácticas

- Validar en el entorno (`GitHub`)
- Mantener diagramas simples
- Evitar lógica compleja en Mermaid
- Tratar los diagramas como código productivo

----

## 8. Lecciones aprendidas

- Mermaid debe validarse en el renderer final (`GitHub`)
- Los diagramas como código requieren el mismo rigor que el código
- Menos sintaxis = menos errores
- **Docs-as-Code** también necesita **troubleshooting**

