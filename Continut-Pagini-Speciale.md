Continutul HTML al paginilor speciale se afla in directorul /include/sections/ in format JSON. Pentru o stocare mai usoara este codificat in base_64.

Pentru a obtine continutul html al acestor pagini, folosim functia `getJsonPageContent('page')`, iar pentru a salva continut in aceste fisiere, flosim `updateJsonPageContent('pagina', 'continut_html')`.