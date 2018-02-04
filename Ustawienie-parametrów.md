Aplikacja umożliwia wybór parametrów podstawowych oraz specyficznych dla wybranego algorytmu.

Parametry podstawowe:
* Sample - próbka, określona osoba,
* Chromosome number - numer chromosomu,
* Begin - początek,
* End - koniec.

Parametry specyficzne dla wybranego algorytmu:
BCFTools ROH:
* AF Default - Częstość alleli, jeśli AF nie jest znana, zostanie użyta podana wartość,
* PL value - Phred quality score. Bezpieczną wartością jest 30, dla błędów w genotypie.
* Recombination rate - Stała szybkość rekombinacji
* Skip hom-ref genotypes (0/0) - Pomiń homotypy genów - domyślnie fałsz
* Skip indels as their genotypes are enriched for errors - Pomiń indele, pownieważ ich genotypy są wzbogacone o błędy.
* Transition probability from HW (Hardy-Weinberg) to AZ (autozygous)
* Transition probability from AZ to HW state 
* Estimate HMM parameters, <float> is the convergence threshold, e.g. 1e-10 (experimental) 

Plink:
* min SNP count
* min length
* max inverse density (kb/SNP)
* max internal gap kb length
* max hets
* scanning window size
* max hets in scanning window hit
* max missing calls in scanning window hit
* min scanning window hit rate
# min overlap rate