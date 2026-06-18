# Tarea Sesión 2

## 1. Parte A: Micro-tarea

He escogido la primera que se ha mencionado entre las sugeridas, validación de un email.

- **Pilar 1 - Herramienta:**

Elijo El Chat de Github Copilot, Al tratarse de una tarea sencilla, entiendo que basta con un buen prompt, donde se aporte el contexto, la tarea y la presentación adecuadas.

- **Pilar 2 - Contexto:**

El lenguaje que elegiré será Java, por ser el que más domino, con gestor de dependencias Maven.

No voy a añadir framework para Java: Spring Boot tiene anotaciones especificas de validación, entre ellas @Email. Entiendo que contar con esta validación resta la capa de aprendizaje dentro de este ejercicio, que al final es el objectivo de este programa.

- **Pilar 3 - Prompt:**

La **estructura** del propt es la siguiente:
- Contexto (aquí irán requisitos y restricciones)
- Tarea
- Presentación (aquí irán los tipos inputs y outputs para el código)


El **prompt** es:

 The programming language is Java 11, and the dependency manager is Maven.
 You will generate the required code inside method called "main", inside the "Main" class.
 Do not generate any other additional method, nor spare class, in order to complete the following task.
 
 The task is to generate code that validates the correct introduction of an email. Use a regular expression for that purpose.
 
 The application is aimed to be used from console. Enable the insertion of the email from console, and once the user push the "Enter" key, apply the validation code.
 In case the inserted email is correct, yield a simple "Email is OK!" to console. In case it is incorrect, print an exception message, describing the problem. Thus, generate the error messages explaining the possible rules not abided, and throw it through a general Exception object.

- **Resultado:**

Funcionó todo bien, a la primera.  Una mejora que hubiese hecho es que el programa no se cerrase, y que permaneciese abierto esperando a una nueva línea.

## Parte B: Instalación de OpenSpec en sandbox

- **Captura:**

![Captura](/snapshot.png)

- **Tres observaciones de la exploración de OpenSpec:**
 
**Observación 1**

En el paso 4 se hablan de "propuestas" y de "specs". Dentro de "openspec/" veo la organización:

openspec
- changes
	    - archive
- specs
- config.yaml
	
Sin llegar a trastear (como indica el enunciado), no puedo llegar a saber dónde se guardan las "proposals",
aunque supongo que los "specs" se guardan en "openspec/specs".

De hecho, no sé qué es una "proposal": ¿Sería el equivalente a un "Implementation plan" en Antigravity? De ser así, 
¿podría ser que en la carpeta "/changes" se guardasen las "proposals", con respecto a los prompts introducidos en chat?

**Observación 2**

He leido el artículo:

https://lzw.me/docs/openspec/es/opsx.html

, y no entiendo en concreto la frase "IDs de artefacto desconocidos en rules generan advertencias".

Hasta ahora había entendido la nueva "perspectiva iterativa" que la IA habilita sobre el spec-driven. 

Sin embargo, no entiendo la frase anterior, cuando se habla de "IDs de artefacto". ¿qué es? Entiendo que justo en el apartado anterior de ese artículo, que habla de "IDs de artefactos por esquema", tendrá que ver con eso, y lo entrelaza con las "rules" del "config.yaml". 

¿Un artefacto es una implementación de un "config.yaml", en el contexto de "openspec"?

**Observación 3**

Ok, creo haberlo entendido. 

Los IDs de artefacto se refieren a las distintas secciones de "rules": proposal, specs, design, tasks.

En realidad, "openspec" lo que proporciona es un marco de cómo trabajar con la IA, y que puede ser modificado desde chat de la IA. ¿Es así?

Esta disposición funciona como un "repositorio" del "config.yaml", ¿verdad?
 
 