# Input file

## Esempio

Da metterne uno un po' più calzante

```
Tag = "test"

Geometry
 L = 4 /* or 16^3x32, or even 16^4 */
 T = 8

Theory
 GaugeAction        =         Wilson 
 Beta               =         3.85
TopoPotential       =         None
Quark = "Up"
 Degeneracy         =         1
 Mass               =         0.001400           /* at physical point ms/ml=~28.15 according to crucs */
 ElecCharge         =         2
Quark               =         "Down"
 Degeneracy         =         1
 Discretiz          =         RootStag           /* <<<<< Kind of fermion */
 Mass               =         0.001400
 ElecCharge         =         -1
Quark               =         "Strange"
 Degeneracy         =         1
 Mass               =         0.0394
 ElecCharge         =         -1
Stout
 NLevels            =         2               /* number of stouting level*/
 Rho                =         0.15            /* strength of the stouting */

/* ////// Gauge and Topo Measures //////// */

Evolution
 NTrajTot           =        800              /* number of traj per run */
 SkipMetro          =        30               /* skip the Metropolis test for the first trajectory */
 TrajLength         =        0                /* traj length in unit of MD time */
 NSteps             =        1                /* number of steps */
 NSubSteps          =        1                /* multiStep not yet implemented, so keep 1 */
 MdResidue          =        1.e-6            /* residue (squared) for MD inversions */
 ActResidue         =        1.e-16           /* residues for the fixed point evaluation */
 NPseudoFerms       =        {2,1,1}

MeasSpinPol
 Operators          =        {(3,0)}
 Residue            =        1e-24

MeasTop
 MeasCorr           =         1
 SmoothMethod       =         Cooling
 NSteps             =         2

GaugeConf
 Path               =        "conf"                 /* file where to store running conf */
 StorePath          =        "stored_conf.%08d"     /* a 5 digit number id will be appended to this string */
 StoreEach          =        1                      /* also 0 should work to avoid storing */
 StoreRunning       =        1                      /* if you put 1, it will store conf at each traj */
 StartCond          =        HOT                    /* HOT or COLD (used only if no conf present at ConfPath) */

Run
 Walltime           =         0
 Seed               =         #Now

#PrintFullInput("/tmp/template")
#PrintScannedInput("/tmp/template_reduced")
#End
```

## Blocco Fermione

- Aggiungere un nuovo tipo di fermione, che si chiami overlap, che abbia i parametri necessari ad applicarlo:
[listare parametri]

- Il kernel da usare potrebbe essere un parametro

## Blocco misura

- Aggiungere un blocco che misura gli autovalori minimi/massimi, per tutti i fermioni di una teoria qualsiasi tra quelle listate come input

- Scgliere Nome

# Kernel

- Attualmente c'è un nuovo file dedicato in  [src/dirac_operators/overlap/dirac_operator_overlap_kernel_portable.cpp](https://github.com/sunpho84/nissa/blob/master/src/dirac_operators/overlap/dirac_operator_overlap_kernel_portable.cpp)

- questo non fa niente di diverso dal caso Wilson a parte gamma5
 
- quindi fondamentalmente è codice duplicato e sarebbe meglio evitarlo, in modo che se avessimo una versione ottimizzata di un kernel, sarebbe automaticamente ottimizzata pure per l'overlap

- ovviamente aggiungere gamma5 e lo shift a parte aggiunge un piccolo overhead...

- in questa maniera uno potrebbe, in un altro momento, usare come kernel quello di Wilson o quello staggered (avendo accortezza di usare il giusto gamma5, che probabilmente è quella a 4 link)

# Autovalori del kernel

- Idealmente si dovrebbe usare la nuova routine che calcola gli autovalori minimi o massimi, ovvero `eigenvalues_of_hermatr_find` in [src/eigenvalues/eigenvalues.hpp](https://github.com/sunpho84/nissa/blob/ab33284bb156071f00648211a1cae6fd5284602e/src/eigenvalues/eigenvalues.hpp#L24). 

- L'alternativa è di usare l'approccio semplicistico di `max_eigenval` in [src/hmc/multipseudo/set_expansions.cpp](https://github.com/sunpho84/nissa/blob/ab33284bb156071f00648211a1cae6fd5284602e/src/hmc/multipseudo/set_expansions.cpp#L30) nel quale si trova solo quello massimo, applicando n volte l'operatore stesso, ed usando "0" per quello minimo (se l'algoritmo zolotaro lavora fino a 0)

# Approssimazione razionale

La strutura che tiene le approssimazioni razionali è definita in [src/new_types/rat_approx.hpp](https://github.com/sunpho84/nissa/blob/ab33284bb156071f00648211a1cae6fd5284602e/src/new_types/rat_approx.hpp#L15)

- Dove sta Zolotoro?
- In quale range funziona?

Poi si può riscalare semplicemente l'approssimazione, sulle linee di quanto fatto in [src/hmc/multipseudo/set_expansions.cpp](https://github.com/sunpho84/nissa/blob/ab33284bb156071f00648211a1cae6fd5284602e/src/hmc/multipseudo/set_expansions.cpp#L233), si potrebbe estrarre da questo contesto la routine, e metterla come metodo stesso dell'approssimazione razionale

# Multishift

- si deve creare un nuovo solver in [src/inverters](https://github.com/sunpho84/nissa/tree/master/src/inverters) prendendo spunto ad esempio da [src/inverters/staggered/cgm_invert_stD2ee_m2_portable.cpp](https://github.com/sunpho84/nissa/blob/master/src/inverters/staggered/cgm_invert_stD2ee_m2_portable.cpp)

- il solver deve prendere i parametri necessari a chiamare il kernel

- si aggiunge anche l'interfaccia che somma automaticamente tutti i termini, come nel file suddetto, che è la cosa che serve

# Operatore Overlap

Questo dev'essere implementato come semplice routine che avvolge e maschera la chiamata al multishift