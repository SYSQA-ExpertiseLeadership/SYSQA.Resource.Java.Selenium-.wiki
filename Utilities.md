# Utilities

Utilities (`Utils`) zijn alle classes en methodes die niet direct temaken hebben met je tests of de `SUT`.
Denk hierbij aan: 
* Een klasse die benodigde records in de database kan stoppen.
* Een klasse die een een kleurcode matched aan de naam van die kleur

Als je project klein is kun je alle `utils` in een aparte folder stoppen.
Wanneer je project uit meerdere projecten bestaat kan het echter lonen om de `utils` naar een eigen project te verplaatsen. Hiermee voorkom je dat je alle klasse gaat delen met alle andere projecten project.

Het utils project brengt scheiding aan tussen de klassen die voor ieder project relevant zijn en de klasse die dat niet zijn.