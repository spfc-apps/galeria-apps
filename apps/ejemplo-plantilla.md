# Aclaramiento de creatinina (ejemplo de la plantilla)

- **Autor:** docentes del Taller de IA de la SPFC
- **Repositorio:** https://github.com/spfc-apps/plantilla-app-spfc · público
- **Estado:** plantilla

## Qué problema resuelve
Calcula el aclaramiento de creatinina por Cockcroft-Gault y guarda cada cálculo.

## Para quién
Es el punto de partida de todas las aplicaciones del taller.

## Qué guarda
`calculos_clcr`: paciente inventado, edad, peso, creatinina, sexo, ClCr y fecha.

## Qué calcula o qué avisa, y con qué fuente
ClCr = (140 − edad) × peso / (72 × creatinina), × 0,85 en mujeres (Cockcroft DW, Gault MH. Nephron. 1976;16(1):31-41).

## Fuentes públicas que consulta
PubMed, openFDA (ficha técnica y FAERS), ClinicalTrials.gov y RxNorm, a través del asistente y del servidor MCP.
