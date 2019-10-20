Welcome to the El-Regreso-del-Picaro wiki!

# Pautas de documentación del código

Todas las clases se estructuran como sigue:

`using System.Collections;`
`using System.Collections.Generic;`
`using UnityEngine;`

`public class ClaseEjemplo : MonoBehavior {`
   `// Constantes`
   `public static CONSTANTE;`

   `// Atributos`
   `private string atributo;`

   `// Métodos`
   `public ClaseEjemplo (string atributo) `
   `{`
      `this.atributo = atributo;`
   `}`

   `public string Atributo { get => atributo; set atributo = value }`

   `public string método (string parámetro) `
   `{`
      `return parámetro;`
   `}`

   `...`

   `void Start() `
   `{`

   `}`

   `void Update() `
   `{`

   `}`
`}`

- **Imports y librerías**: Se importan todas las librerías necesarias para el funcionamiento. Por defecto, las de Unity.
- **Constantes**: En esta parte se definen las constantes que se utilizan en el código. Son públicas para que sean accesibles desde el editor de Unity. Por la misma razón, no se colocan como `static`, o `const`. Los nombres se escriben en mayúsculas separadas por "_".
- **Atributos**: En esta parte se colocan todos los atributos de clase. Los mismos están definidos en la documentación del juego.
- **Métodos**: Similar al anterior. En esta parte se colocan todos los métodos de clase. Los mismos están definidos en la documentación del juego. Los setters, los getters y el constructor son autogenerados con VisualStudio, y tienen el formato que se muestra en el ejemplo.
- **Ciclos y funciones de Unity**: Se colocan al final del código para que sean fáciles de encontrar.
