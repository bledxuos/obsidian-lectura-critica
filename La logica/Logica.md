Es la ==ciencia del razonamiento==. El razonar posee varias aplicaciones y, tradicionalmente, la ==argumentación== es una de las aplicaciones más importantes. Los razonamientos que estudia la lógica se llaman ==«argumentos»== o ==esquemas de argumentación==, donde el objetivo de la lógica es ==descubrir lo que hace válido== un argumento o que la ==inferencia== sea válida.
## Razonamiento
Este es un ==proceso mental== por el cual una persona usa la información disponible para llegar a una ==conclusión, solución o idea==, derivando esto en un argumento o una falacia.

## Juicio - Premisa - Proposición
Es la ==relación (afirmativa o negativa)== que se establece entre un ==sujeto y un predicado==. Las proposiciones pueden ser verdaderas o falsas, pero ==solo es posible afirmarlas o negarlas==, ya que una pregunta se puede responder, una orden se puede dar y una exclamación puede proferirse, pero ninguna de ellas puede ser afirmada o negada, ni tampoco se les puede juzgar como verdaderas o falsas.
Además, las proposiciones pueden ser oraciones, pero ==no todas las oraciones pueden ser una proposición==.
- ==Clasificación de las proposiciones==:
	- **Por cualidad** (relación sujeto-predicado):
		- ==Afirmativa==: cuando la relación sujeto-predicado es conveniente, siendo *S es P*.
		- ==Negativa==: cuando la relación sujeto-predicado no es conveniente, siendo *S no es P*.
	- **Por cantidad** (lo que abarca el sujeto):
		- ==Universal==: si el sujeto abarca todo o la mayoría de las entidades, expresándose como *Todo S es P*.
		- ==Particular==: si el sujeto abarca solo algunos casos específicos de las entidades o casos, expresándose como *Algún S es P*.
### Tipos de proposiciones
- Simples:
	  Afirman o niegan un solo hecho (es decir, solo tienen una oración).
- Compuestas:
	Esta es aquella proposición que contiene 2 o más proposiciones simples que se unen por medio de diferentes operadores lógicos, que son:
	- Conjunción (y): En donde la proposición será verdadera si ambas partes son verdaderas. Por ejemplo: Yo tengo cáncer y no hay cura.
	- Disyunción (o): La proposición disyuntiva será verdadera si al menos una de sus partes es verdadera. Por ejemplo: Es de noche o es de día.
	- Condición (si S entonces P): Esta posee una forma donde A es el antecedente-condición-hipótesis y B será el resultado o consecuente. Por ejemplo: Si me ejercito mucho, entonces ganaré musculatura.
## Tablas de verdad
Estas muestran todas las combinaciones posibles de verdad o falsedad entre las premisas que se analizan, mostrando así las relaciones existentes entre premisas.
Usualmente se suele usar S y P, donde S sería la primera proposición y P sería la segunda; en la tabla se vería así:
S: Hoy estudié mucho - afirmación

| S   |
| --- |
| V   |
| F   |
Sin embargo, si vamos a negar una proposición (¬), se invertirá el valor de S, donde la tabla quedaría como:
S: Hoy estudié mucho - afirmación
¬S: Hoy no estudié mucho - negación

| S   | ¬S  |
| --- | --- |
| V   | F   |
| F   | V   |
Si, por ejemplo, tenemos una proposición compuesta por ==conjunción== (^), será ==verdadera solo si las dos premisas son verdaderas==; de lo contrario, será falsa:
S: Tengo un perro
P: Compro comida para perros
S ^ P: Tengo un perro y compro comida para perros

| S   | P   | S ^ P |
| --- | --- | ----- |
| V   | V   | V     |
| V   | F   | F     |
| F   | V   | F     |
| F   | F   | F     |
Además de que, dentro de los conjuntos, una *conjunción* es la *intersección* de los conjuntos.

Si la proposición tiene una ==disyunción== (v) y una de sus premisas es verdadera, entonces es verdadera; sin embargo, ==si ambas son falsas, entonces será falsa==:
1. S: Hoy hace sol.
2. P: Está lloviendo. 
3. S v P: Hoy hace sol o está lloviendo.

| S   | P   | S v P |
| --- | --- | ----- |
| V   | F   | V     |
| F   | V   | V     |
| V   | V   | V     |
| F   | F   | F     |
Dentro de los conjuntos, si es una *disyunción*, es la *unión* de los conjuntos.

Si la proposición tiene una condicional (Si... entonces...), será ==falsa si y solo si la condición (S) se cumple, pero no el resultado (P)==; en los demás casos, será verdadera:
1. S: Estudio.
2. P: Entré a estudiar medicina.
3. S $\rightarrow$  P: Si estudio, entonces entraré a estudiar medicina.

| S   | P   | S $\rightarrow$ P |
| --- | --- | ----------------- |
| V   | V   | V                 |
| V   | F   | F                 |
| F   | V   | V                 |
| F   | F   | V                 |
Si la proposición es ==bicondicional== (Si y solo si), solamente será ==verdadera si ambas premisas tienen el mismo valor de verdad==, o sea, si son verdaderas o falsas; si alguna es verdadera y la otra falsa, será falsa entonces. La bicondicional se vería así: S ==<->== P.
1. S: Tengo sida.
2. P: Tuve sexo.
3. S $\leftrightarrow$ P: Tengo sida si y solamente si tuve sexo.

| S   | P   | S $\leftrightarrow$ P |
| --- | --- | --------------------- |
| V   | V   | V                     |
| V   | F   | F                     |
| F   | V   | F                     |
| F   | F   | V                     |
¿Cómo quedaría la tabla entonces con los conectores vistos?

| S   | P   | S ^ P | S v P | S $\rightarrow$ P | S $\leftrightarrow$ P |
| --- | --- | ----- | ----- | ----------------- | --------------------- |
| V   | V   | V     | V     | V                 | V                     |
| V   | F   | F     | V     | F                 | F                     |
| F   | V   | F     | V     | V                 | F                     |
| F   | F   | F     | F     | V                 | V                     |

### Creador de las tablas
El padre de estas tablas fue el filósofo *Ludwig Wittgenstein*, que las expuso en su obra "*El Tractatus Logico-Philosophicus*". Además de que también se reconoce al lógico estadounidense *Charles Peirce* como uno de los primeros en usarlas de forma rudimentaria en los finales del siglo XIX.

## Inferencia
Es un proceso mental o lógico por el cual nosotros **llegamos a la conclusión a partir de la información previa** (ya conocida), como la de hechos, premisas, proposiciones o evidencias. Siendo este un *mecanismo vital del pensamiento*, porque nos permite deducir, inducir o <u>interpretar la información sin la necesidad de que esté explícitamente expresada</u> en el texto. 
Siendo una clave en el razonamiento lógico, la argumentación, la lectura crítica y la toma de decisiones, ya que nos permite conectar ideas y extraer significados más allá de lo evidente. Esta inferencia depende entre las premisas y la conclusión, donde la inferencia puede ser deductiva, inductiva o abductiva, cada una teniendo sus diferentes grados de veracidad.
### Tipos de inferencias
Tenemos 2 tipos de inferencias que dependen o varían según cómo lleguemos a la conclusión:
1. Según el tipo de razonamiento lógico:
	1.   Inferencia deductiva (de lo más a lo menos): Esta va desde lo más general hasta lo más particular o específico. ==Si las premisas son verdaderas **y la estructura es válida**, la conclusión es necesariamente verdadera.==
	2. Inferencia inductiva (de lo menos a lo más): En esta vamos desde lo específico hasta lo más general, donde se basa en la ==observación de los casos más específicos para crear una fórmula general==.
	3. Inferencia abductiva (==dar la explicación más razonable==): Esta se basa en la mejor explicación posible con la información disponible para poder llegar a una respuesta o conclusión; sin embargo, no garantizan una certeza, pero al menos dan una respuesta que suena razonable.
2.  Según su uso en la lectura crítica:
	1. Inferencia lógica: Esta inferencia se basa en la estructura del texto y en la relación de causa - efecto.
	2. Inferencia contextual: Se deduce por medio de las *palabras clave* del texto o el tono.
	3. Inferencia predictiva: Con esta inferencia se puede predecir consecuencias según la información que se dio.
	4. Inferencia de Intención del Autor: Se llega a esta por medio del objetivo del autor, su perspectiva, tono o propósito.

## Argumentos
Un argumento ==es un conjunto de razones o evidencias== que se presentan de manera estructurada u organizada para ==apoyar o contradecir una afirmación==, conclusión o punto de vista. Todo con el fin de persuadir a una audiencia de la validez o invalidez de una idea o veracidad o falsedad de la proposición.
### Esquemas de argumentación
Esta es una estructura lógica que organiza las relaciones entre premisas y conclusiones de un argumento. Siendo, por así decirlo, como plantillas que usamos para razonar de cierta manera en un tipo de situación específico.
Estos esquemas argumentales son comunes tanto en el uso cotidiano como en los contextos especializados, con una función principal de presentar los elementos clave de un argumento: las premisas, la conclusión y la forma en la que esas premisas justifican o sustentan esa conclusión, además de que, de paso, ==ayudan a revisar la validez y solidez de un razonamiento.==
- Argumentación por **causa** (==Causa/efecto==): Este busca establecer que X cosa es la causa de Y cosa. Por ejemplo: P1: Yo estudio mucho esta semana. P2: Estudiar arduamente genera buenos resultados. Conclusión: Tendré buenos resultados.
- Argumentos por **analogía** (Comparación): Esta ==compara dos situaciones similares== para justificar la conclusión. Por ejemplo: P1: Necesito dormir para estar bien. P2: Estoy feliz por estar bien. Conclusión: Dormí bien.
- Argumento de **autoridad**: Se ==apoya en la opinión de una figura reconocida en un tema.== Por ejemplo: P1: Carlos dijo que las células son microorganismos pequeños. P2: Carlos es biólogo. Conclusión: ¿Él ha estudiado arduamente?
- Argumento **práctico**: Este mantiene que ==algo debe hacerse o no hacerse por sus consecuencias prácticas.== Por ejemplo: P1: Si estudio arduamente, entro a medicina. P2: Estudiar arduamente es la clave. Conclusión: Debo estudiar arduamente. 
- Argumentación por **ejemplificación**: Este ==presenta uno o más ejemplos== para apoyar una afirmación general. 
  Su estructura sería: P1: En los casos A, B y C se cumple que D. Conclusión: es posible que D se cumpla en general.
- Argumento **lógico** (Deducir): Son argumentos donde ==nacen a partir de generalidades para dar una conclusión específica==.

## Datos extras
1. Modus ponens: Si el ==antecedente es verdadero==, entonces su ==consecuente será verdadero== también. Su estructura es: Si P $\rightarrow$  Q = P es verdadero, por lo tanto, Q será verdadero. 
   Ejemplo: Si yo soy gay, entonces chupo pene. Por lo tanto, yo chupo pene.
2. Modus tollens: Si el antecedente no es verdadero, su consecuente no va a ser verdadero. Su estructura es: P $\rightarrow$  Q = ¬P, entonces Q es falso.
   Ejemplo: Hoy yo fui a trabajar, entonces me colé en Transmilenio = (¬) Hoy no fui a trabajar, entonces no me colé en Transmilenio.
3. Silogismo disyuntivo (Al menos una...): Si una de las premisas es falsa, entonces la otra debe ser verdadera. Su estructura es: P v Q = ¬P $\rightarrow$  Q.
   Ejemplo: Hoy estudio o me pierdo en su mirada $\rightarrow$  Hoy no estudié, pero sí me perdí en su mirada...
4. Simplificación (Ambas son verdaderas): Si una conjunción es verdadera, entonces cada una de sus premisas es verdadera. Su estructura es: P ^ Q.
   Ejemplo: Soy médico y cirujano. Por lo tanto: Yo soy médico. Yo soy cirujano.
En resumen, el proceso sería algo como:
Razonamiento / Premisa-Proposición / Inferencia / Argumento.

Universal (U): Es un conector universal, donde o todos o ninguno de los elementos lo hará. También puede ser representado por una A al revés.
Existencial (E): Este toma una parte del todo, siendo un singular o particular.
También puede ser representado por una E al revés.















