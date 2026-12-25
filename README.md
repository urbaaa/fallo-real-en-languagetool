# fallo-real-en-languagetool

Arreglo para un fallo del corrector de español de [LanguageTool](https://github.com/languagetool-org/languagetool), relacionado con el issue [#11497](https://github.com/languagetool-org/languagetool/issues/11497).

**Estado:** todavía no se ha enviado a LanguageTool.

## El fallo

LanguageTool marca como faltas de ortografía palabras correctas como `ionósfera`, `biósfera` o `estratósfera`. Son las formas preferidas en América; en España se usan `ionosfera`, `biosfera` y `estratosfera`. Véase [«-sfera» en el Diccionario panhispánico de dudas](https://www.rae.es/dpd/-sfera).

El issue solo menciona `ionósfera`, pero el fallo afecta a 16 palabras:

astenósfera, biósfera, cromósfera, ecósfera, estratósfera, exósfera, fotósfera, geósfera, hidrósfera, ionósfera, litósfera, magnetósfera, mesósfera, noósfera, termósfera y tropósfera.

## El arreglo

El parche [`0001-es-accept-osfera-variants.patch`](./0001-es-accept-osfera-variants.patch) añade esas palabras, en singular y plural:

- `hunspell/spelling.txt`: el corrector las acepta.
- `added.txt`: se reconocen como sustantivos femeninos, así que también se detectan errores de concordancia («El biósfera terrestre» → «La biósfera»).
- Tests nuevos en `MorfologikSpanishSpellerRuleTest` y `SpanishTaggerTest`.

El corrector no distingue por países: las formas con tilde también se aceptan en español de España.

## Cómo aplicarlo

Creado sobre el commit `39fb0d0859ce780ce5fabb503ca3f1bbbd5a0050` de LanguageTool.

```sh
git clone https://github.com/languagetool-org/languagetool
cd languagetool
git am --keep-non-patch /ruta/a/0001-es-accept-osfera-variants.patch
mvn install -DskipTests -pl languagetool-language-modules/es -am
mvn test -pl languagetool-language-modules/es
```

## Resultado de los tests

Los tests nuevos fallan sin el arreglo y pasan con él. En el módulo de español se ejecutaron 30 tests: 29 pasan y 1 se omite (`SpanishConcurrencyTest`, que este parche no modifica).

## Créditos

Hecho con ayuda de Claude (IA). El parche modifica ficheros de LanguageTool, que se distribuye bajo la licencia LGPL 2.1 o posterior.
