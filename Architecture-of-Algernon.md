![here](https://cloud.githubusercontent.com/assets/10118059/16648499/9b26b992-4434-11e6-8a2f-74c9c2622de2.png)

legend:
* pink  -  0 software          
* yellow - GUI                 
* blue   - application software 
* green  - technology software 

Classification according to Siedersleben2004 (Moderne Software-Architektur. J. Siedersleben; dpunkt, 2004.)

## Basic functioning of Algernon

Algernon is currently based on a **very** simple search procedure, which should probably adapted very soon.

1. All searchable items are created in `ALGItemProvider initializeItems`
2. When entering a search term the whole list is linearly matched with different `ALGItemFilter`'s
3. Matching results are displayed in the result list