
# 📖 Lexicon Bíblico - Datos

Datos bíblicos en hebreo con análisis morfológico completo para la app Lexicon.

## 📚 Estructura

## 📄 Formato de los Archivos JSON

Cada archivo contiene un array de versículos con esta estructura:

```json
[
  {
    "id": 1,
    "referencia": "Génesis 1:1",
    "hebreo": "בְּרֵאשִׁ֖ית בָּרָ֣א אֱלֹהִ֑ים...",
    "traduccion": "",
    "palabras": [
      {
        "texto": "בְּרֵאשִׁ֖ית",
        "raiz": "רֹאשׁ",
        "tipo": "Sustantivo",
        "significado": "principio, cabeza",
        "gramatica": {
          "genero": "Femenino",
          "numero": "Singular",
          "estado": "Constructo"
        }
      }
    ]
  }
]
---

### Paso 4: Verificar que NO Queden Marcadores de Conflicto

**Busca en el archivo:** `Ctrl + F` → busca `<<<<<`

✅ **Si no encuentra nada**, ¡perfecto! No hay más conflictos.

❌ **Si encuentra algo**, elimínalo.

---

### Paso 5: Guardar el Archivo

**Presiona:** `Ctrl + S`

🎉 **El nombre del archivo en VS Code debería cambiar de rojo a blanco**, lo que significa que el conflicto se resolvió.

---

### Paso 6: En PowerShell, Ejecuta Estos Comandos

```powershell
cd C:\Users\hugop\OneDrive\Desktop\lexicon-biblico-datos