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