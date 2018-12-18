# Measurement files

Head up to `src/measures`

If the measure involves fermions, it is convenient to take as an example one of the file in the `fermions` directory. If it does not, take as a reference the `gauge` directory.

- Create two new files, a `cpp` and a `hpp` with the name of the measurement to be added, e.g. `my_cool_measurement.cpp`, and place them in `src/operations/fermions` or `src/operations/`
- Add them to the `Makefile.am`

# Data structures

The file `.hpp` must contain the structures which list all parameters of the measure. A fermionic measure inherit from `base_fermionic_meas_t`, hence it comes with a set of predefined pars, such as `nhits`, `ncopies`, `itheory` etc. Give a proper name to the structure, e.g. `my_new_meas_pars_t` and rename all relevant methods.

To add a new variable, you need to
- Add the variable itself, placing e.g. `double my_new_var;` in the struct
- Add a predefined value, to be used if the input file does not list it, by adding a method: 
```
double def_my_new_var()
{
  return 0.124134;
}
```
- Include the variable in the `is_nonstandard` method, which check if the variables has the default value
- Add it to the initialization, i.e. in the constructor, `my_new_meas_pars_t()`, *taking care to put in the correct order as they are listed in the `struct*` to avoid complains at compile time

Now go to the `.cpp` corresponding file, where the method `get_str` is implemented, and insert a new line at the proper point, to print the variable, checking the default value or bypassing the check if required:

`    if(my_new_var!=def_my_new_var() or full) os<<" MyNewVar\t=\t"<<mynew_var<<"\n";`

# Driver.hpp

Add in the list of measurement the corresponding data structure

```
    //fermionic measures
    std::vector<meson_corr_meas_pars_t> meson_corr_meas;
    std::vector<nucleon_corr_meas_pars_t> nucleon_corr_meas;
    std::vector<my_new_meas_pars_t> my_new_meas;   // <---
```

or 

```
    //gauge measures
    std::vector<gauge_obs_meas_pars_t> plaq_pol_meas;
    std::vector<top_meas_pars_t> top_meas;
    std::vector<my_new_meas_pars_t> my_new_meas; // <---
```

and include a method to push a new measure in the list

```
    //add
    void add_meson_corr_meas(meson_corr_meas_pars_t &m){meson_corr_meas.push_back(m);}
    void add_nucleon_corr_meas(nucleon_corr_meas_pars_t &m){nucleon_corr_meas.push_back(m);}
    void add_my_new_meas(my_new_meas_pars_t &m){my_new_meas.push_back(m);} // <---
```

or

```
    //add
    void add_plaq_pol_meas(gauge_obs_meas_pars_t &m){plaq_pol_meas.push_back(m);}
    void add_top_meas(top_meas_pars_t &m){top_meas.push_back(m);}
    void add_my_new_meas(my_new_meas_pars_t &m){my_new_meas.push_back(m);} // <---
```

Then add it to the `get_str` method, below

```
      os<<vector_get_str(spinpol_meas,full);
      os<<vector_get_str(qed_corr_meas,full);
      os<<vector_get_str(my_new_meas,full); // <---
```

# parser.ypp

Add the new measurement in the `union`:

```
%union
{
[...]
    nissa::magnetization_meas_pars_t *magnetization_meas;
    nissa::minmax_eigenvalues_meas_pars_t *minmax_eigenvalues_meas;
    nissa::my_new_meas_pars_t *my_new_meas; // <---
[...]
```
then add below a type for the rule to be parsed, and add all variables to be recognized:

```
//magnetization
%type <magnetization_meas> magnetization_meas
%token TK_MEAS_MAGNETIZ
//my_new_meas <-------
%type <my_new_meas> my_new_meas 
%type <int_numb> my_new_meas_par1
%token TK_MY_NEW_MEAS_PAR1
%type <double_numb> my_new_meas_par2
%token TK_MY_NEW_MEAS_PAR2
```
where the type `int_numb` or `double_numb` must match the actual data type, and possibly the parameter are already defined (e.g. `noise_type`, `residue`, etc).

Then add to the list of rules to parse:

```global_specify: geometry
////////////////////// tag ////////////////////////
[...]
              | magnetization_meas {driver->add_magnetization_meas(*$1);delete $1;}
              | my_new_meas {driver->add_my_new_meas(*$1);delete $1;}
```

Add the whole rule to parse the measurement block:

```
////////////////////// MY_NEW_MEAS /////////////////////////////////

my_new_meas: TK_MY_NEW_MEAS {$$=new my_new_meas_pars_t();}
           | my_new_meas each {$$->each=$2;}
           | my_new_meas after {$$->after=$2;}
           | my_new_meas path {$$->path=(*$2);delete $2;}
           | my_new_meas residue {$$->residue=$2;}
           | my_new_meas itheory {$$->itheory=$2;}
           | my_new_meas ncopies {$$->ncopies=$2;}
           | my_new_meas noise_type {$$->rnd_type=$2;}
           | my_new_meas nhits {$$->nhits=$2;}
           | my_new_meas my_new_meas_par1 {$$->my_new_meas_par1=$2;}
           | my_new_meas my_new_meas_par2 {$$->my_new_meas_par2=$2;}
;
```
And a new rule to detect the parameters, if that is not already a parameter of some other measure:

```
my_new_meas_par1: TK_MY_NEW_MEAS_PAR1 '=' int_numb {$$=$3;};

my_new_meas_par2: TK_MY_NEW_MEAS_PAR1 '=' double_numb {$$=$3;};
```
# tokenizer.lpp

Add the rule to detect the command to measure:

```
MeasMinMaxEigenval DEBUG_PRINTF("Found MeasMinMaxEigenval\n");return TK_MEAS_MIN_MAX_EIGENVAL;
MyNewMeas DEBUG_PRINTF("Found MyNewMeas\n");return TK_MY_NEW_MEAS;
```

and the rule to detect the new parameters:

```
MyNewMeasPar1 DEBUG_PRINTF("Found MyNewMeasPar1\n");return TK_MY_NEW_MEAS_PAR1
MyNewMeasPar2 DEBUG_PRINTF("Found MyNewMeasPar2\n");return TK_MY_NEW_MEAS_PAR2
```